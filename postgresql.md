## Create role

```
CREATE ROLE cassiopeia WITH LOGIN CREATEDB PASSWORD 'twinfang';
```

## 起動

```
$ pg_ctl -D /usr/local/var/postgres9.5.3 start
```

## sql流す

```
psql -U postgres lgtmoon < hoge.sql
```