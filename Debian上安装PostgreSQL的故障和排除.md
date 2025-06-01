

命令如下：
```bash
apt install postgresql
```
#可能是apt信息错误，报错
```bash
E: Failed to fetch http://deb.debian.org/debian/pool/main/p/postgresql-15/postgresql-client-15_15.12-0%2bdeb12u2_amd64.deb  404  Not Found [IP: 146.75.46.132 80]
E: Failed to fetch http://deb.debian.org/debian/pool/main/p/postgresql-15/postgresql-15_15.12-0%2bdeb12u2_amd64.deb  404  Not Found [IP: 146.75.46.132 80]
E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?
```
我没有运行`apt-get update`，而是用了`apt install postgresql  --fix-missing`，错误依旧，就自己在网上找安装包，结果没有这个版本，就下载了另一个相近的版本。
```
wget http://ftp.us.debian.org/debian/pool/main/p/postgresql-15/postgresql-client-15_15.13-0+deb12u1_amd64.deb
wget http://ftp.us.debian.org/debian/pool/main/p/postgresql-15/postgresql-15_15.13-0+deb12u1_amd64.deb
```
用`dpkg -i postgresql-client-15_15.13-0+deb12u1_amd64.deb`安装的时候，又报错说
```bash
dpkg: dependency problems prevent configuration of postgresql-client-15:
 postgresql-client-15 depends on libpq5 (>= 15.13); however:
  Version of libpq5:amd64 on system is 15.12-0+deb12u2.
```
又下载了个同版本的`wget http://ftp.de.debian.org/debian/pool/main/p/postgresql-15/libpq5_15.13-0+deb12u1_amd64.deb`，安装了这个版本的libpq5后，安装客户端不报错了。
`dpkg -i postgresql-15_15.13-0+deb12u1_amd64.deb`后启动数据库还是有错
```bash
/usr/lib/postgresql/15/bin/pg_ctl start -D  /var/lib/postgresql/15/main
waiting for server to start....postgres: could not access the server configuration file "/var/lib/postgresql/15/main/postgresql.conf": No such file or directory
 stopped waiting
```
那个目录下确实没有`postgresql.conf`文件，但有`postgresql.auto.conf` 文件，而且它的内容是空白的，网上说建立空白`postgresql.conf`也行，于是`cp postgresql.auto.conf postgresql.conf`后再次启动，继续报错，比上次有进步：
```bash
waiting for server to start....2025-05-31 07:40:55.082 GMT [16] LOG:  starting PostgreSQL 15.13 (Debian 15.13-0+deb12u1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 12.2.0-14+deb12u1) 12.2.0, 64-bit
2025-05-31 07:40:55.082 GMT [16] LOG:  listening on IPv4 address "127.0.0.1", port 5432
2025-05-31 07:40:55.085 GMT [16] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2025-05-31 07:40:55.087 GMT [16] LOG:  could not open configuration file "/var/lib/postgresql/15/main/pg_hba.conf": No such file or directory
2025-05-31 07:40:55.087 GMT [16] FATAL:  could not load pg_hba.conf
```
继续照抄网上的内容，自己编辑pg_hba.conf的内容如下：
```bash
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" 是仅在本地机器上通过UNIX域套接字连接的服务。
# "host" 是仅在本地机器上通过TCP/IP连接的服务。
# IPv4 支持 IPv4 和 IPv6 连接协议。
# IPv6 仅支持 IPv6 连接协议。
local   all             all                                     trust
# "local" connections, 无需身份验证
host    all             all             127.0.0.1/32            trust

# "host" connections, 身份验证方法是 md5
host    all             all             0.0.0.0/0               md5

# "hostssl" connections, 身份验证方法是 cert
hostssl all             all             0.0.0.0/0               cert
```
再次启动就不报错了。用psql测试连接成功。
```sql
psql -d postgres
psql (15.13 (Debian 15.13-0+deb12u1))
Type "help" for help.

postgres=# select version();
#测试连接字符串也成功了
psql postgres://postgres@127.0.0.1/postgres
```
在duckdb中, 
```sql
duckdb> load postgres;
duckdb> ATTACH 'dbname=postgres user=postgres host=127.0.0.1' AS db (TYPE postgres);
duckdb> create table db.t(a int);
duckdb> insert into db.t values(1);
duckdb> select * from db.t;
```
之所以出现这么多问题，估计是没有运行`apt-get update`造成的，以后要注意。