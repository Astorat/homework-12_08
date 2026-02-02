# Домашнее задание к занятию «Резервное копирование баз данных» - `Щербак С.А.`
   
---

### Задание 1

`1.1. Восстановление данных в полном объёме за предыдущий день`

```
 Решение: Полное ежедневное резервное копирование (Full Backup)**

- Полное резервное копирование каждую ночь
- Хранение копий за последние 7-30 дней
- Автоматизация через cron/Task Scheduler

Плюсы: Простота восстановления, независимость копий  
Минусы: Большой размер, длительное время создания
```

`1.2. Восстановление данных за час до предполагаемой поломки`

```
Решение: Полное + инкрементное копирование + журналы транзакций**

1. Полное резервное копирование - 1 раз в день/неделю
2. Инкрементное резервное копирование - каждый час
3. Архивирование WAL/Binary Logs - непрерывно

Восстановление:
1. Восстановить полную копию
2. Применить инкрементные копии
3. Применить журналы транзакций до нужной точки времени (Point-in-Time Recovery)
```
`1.3.* Моментальное переключение при поломке`

```
Да, возможно. Основные варианты:

 1. Репликация Master-Slave
- Автоматический failover при отказе мастера
- Время переключения: 5-30 секунд
- Технологии: PostgreSQL (Streaming Replication + Patroni), MySQL (Replication + Orchestrator)

 2. Синхронная репликация
- Данные одновременно записываются на несколько серверов
- Время переключения: < 5 секунд, RPO = 0
- Технологии: PostgreSQL Synchronous Replication, MySQL Group Replication
```
### Задание 2

` 2.1. Команды резервирования и восстановления`

`Резервное копирование (pg_dump):`
```bash
# Базовая команда
pg_dump -h localhost -U postgres -d mydatabase -F c -f /backup/mydatabase.dump

# С сжатием
pg_dump -h localhost -U postgres -d mydatabase -F c -Z 9 -f /backup/mydatabase.dump

# Все базы данных
pg_dumpall -h localhost -U postgres -f /backup/all_databases.sql

# Только схема
pg_dump -h localhost -U postgres -d mydatabase -s -f /backup/schema_only.sql

# Конкретная таблица
pg_dump -h localhost -U postgres -d mydatabase -t employees -f /backup/employees.dump

# Физическое копирование
pg_basebackup -h localhost -U postgres -D /backup/base -F tar -z -P
```
`Восстановление (pg_restore):`
```bash
# Базовая команда
pg_restore -h localhost -U postgres -d mydatabase -c /backup/mydatabase.dump

# С созданием новой БД
pg_restore -h localhost -U postgres -C -d postgres /backup/mydatabase.dump

# Многопоточное (быстрее)
pg_restore -h localhost -U postgres -d mydatabase -j 4 /backup/mydatabase.dump

# Из plain SQL
psql -h localhost -U postgres -d mydatabase -f /backup/mydatabase.sql
```

`2.1.* Автоматизация процесса резервного копирования`

`Да, процесс можно и нужно автоматизировать:`
```
Способ 1: Использование Cron (Linux) или Task Scheduler (Windows)
Способ 2: Использование pgBackRest
Способ 3: Непрерывное архивирование WAL (Write-Ahead Logging)
```

### Задание 3

`3.1. Инкрементное резервное копирование MySQL`

`Реализация через бинарные логи (binary logs):`

` 1: Включение бинарного логирования`
```ini
# my.cnf или my.ini
[mysqld]
log-bin=/var/log/mysql/mysql-bin
server-id=1
binlog_format=ROW
expire_logs_days=7
max_binlog_size=100M
```
```bash
sudo systemctl restart mysql
```

` 2: Полная резервная копия`
```bash
# С mysqldump
mysqldump -u root -p --all-databases --single-transaction --flush-logs --master-data=2 > /backup/full_$(date +%Y%m%d).sql

# С Percona XtraBackup
xtrabackup --backup --target-dir=/backup/full_$(date +%Y%m%d) --user=root --password=pass
```

` 3: Инкрементное копирование`
```bash
#!/bin/bash
# mysql_incremental_backup.sh

BACKUP_DIR="/backup/mysql/incremental"
MYSQL_BINLOG_DIR="/var/log/mysql"

mkdir -p $BACKUP_DIR
mysql -u root -p -e "FLUSH LOGS;"
rsync -av --remove-source-files $MYSQL_BINLOG_DIR/mysql-bin.[0-9]* $BACKUP_DIR/
```
`Настройка в crontab (каждый час):`
```bash
0 * * * * /usr/local/bin/mysql_incremental_backup.sh >> /var/log/mysql_incr.log 2>&1
```

` 4: Восстановление`
```bash
# 1. Восстановить полную копию
mysql -u root -p < /backup/full_20260202.sql

# 2. Применить бинарные логи
mysqlbinlog /backup/mysql/incremental/mysql-bin.000002 | mysql -u root -p

# Несколько логов сразу
mysqlbinlog /backup/mysql/incremental/mysql-bin.{000002,000003,000004} | mysql -u root -p

# До конкретной точки времени (PITR)
mysqlbinlog --stop-datetime="2026-02-02 14:30:00" /backup/mysql/incremental/mysql-bin.000002 | mysql -u root -p
```

`Использование Percona XtraBackup для инкрементного копирования:`
```bash
# Полное
xtrabackup --backup --target-dir=/backup/full

# Инкрементные
xtrabackup --backup --target-dir=/backup/inc1 --incremental-basedir=/backup/full
xtrabackup --backup --target-dir=/backup/inc2 --incremental-basedir=/backup/inc1

# Восстановление
xtrabackup --prepare --apply-log-only --target-dir=/backup/full
xtrabackup --prepare --apply-log-only --target-dir=/backup/full --incremental-dir=/backup/inc1
xtrabackup --prepare --target-dir=/backup/full --incremental-dir=/backup/inc2
xtrabackup --copy-back --target-dir=/backup/full
chown -R mysql:mysql /var/lib/mysql
```