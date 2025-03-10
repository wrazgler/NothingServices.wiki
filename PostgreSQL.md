# [PostgreSQL](https://www.postgresql.org)
## [psql](https://www.postgresql.org/docs/current/app-psql.html)
#### Соединение
```shell
psql -d <dbname> -u <username>
```
#### Справка
```shell
\?
```
#### Список баз данных
```shell
\l
```
#### Список таблиц
```shell
\dt
```
- Завершить сеанс
```shell
\q
```
## [pg_dump](https://postgrespro.ru/docs/postgresql/9.6/app-pgdump)
#### Создать резервную копию базы данных пользовательского формата
```shell
pg_dump \
       --blobs \
       --compress=5 \
       --dbname=postgres_db \
       --file="/File/Path/FileName.FileExtension" \
       --host=localhost \
       --format=custom \
       --no-owner \
       --poer=5432 \
       --verbose \
       --username=postgres
```
## [pg_restore](https://postgrespro.ru/docs/postgresql/9.6/app-pgrestore)
#### Восстановить базу данных из резервной копии
```shell
pg_restore \
       --clean \
       --create \
       --dbname=postgres_db \
       --host=localhost \
       --no-acl \
       --no-owner \
       --verbose \
       --username=postgres \
       < /File/Path/FileName.FileExtension
```