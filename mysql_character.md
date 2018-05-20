> MYSQL版本: 5.7

### 字符集和字符序
+ 字符集(character set): 定义了字符以及字符的编码。

+ 字符序(collation): 定义了字符的比较规则。

### MySQL支持的字符集和字符序

查看支持的字符集
```
show character set;
```
或
```
select * from information_schema.character_sets;
```

查看支持的字符序
```
show collation where charset = 'utf8';
```
或
```
select * from information_schema where character_set_name = 'utf8';
```

### MySQL默认字符集
MySQL对于字符集的指定可以细化到一个数据库，一张表，一列。
1. 编译MySQL 时，指定了一个默认的字符集，这个字符集是 latin1；
2. 安装MySQL 时，可以在配置文件 (my.cnf) 中指定一个默认的的字符集，如果没指定，这个值继承自编译时指定的；
3. 启动mysqld 时，可以在命令行参数中指定一个默认的的字符集，如果没指定，这个值继承自配置文件中的配置,此时 character_set_server 被设定为这个默认的字符集；
4. 当创建一个新的数据库时，除非明确指定，这个数据库的字符集被缺省设定为character_set_server；
5. 当选定了一个数据库时，character_set_database 被设定为这个数据库默认的字符集；
6. 在这个数据库里创建一张表时，表默认的字符集被设定为 character_set_database，也就是这个数据库默认的字符集；
7. 当在表内设置一栏时，除非明确指定，否则此栏缺省的字符集就是表默认的字符集；

### 查看mysql全局字符集配置信息
使用mysqlclient(mysql -uroot -p)登录后，执行
```
mysql> show variables like 'coll%';
+----------------------+-------------------+
| Variable_name        | Value             |
+----------------------+-------------------+
| collation_connection | latin1_swedish_ci |
| collation_database   | latin1_swedish_ci |
| collation_server     | latin1_swedish_ci |
+----------------------+-------------------+
3 rows in set (0.01 sec)

mysql> show variables like 'character%';
+--------------------------+----------------------------+
| Variable_name            | Value                      |
+--------------------------+----------------------------+
| character_set_client     | latin1                     |
| character_set_connection | latin1                     |
| character_set_database   | latin1                     |
| character_set_filesystem | binary                     |
| character_set_results    | latin1                     |
| character_set_server     | latin1                     |
| character_set_system     | utf8                       |
| character_sets_dir       | /usr/share/mysql/charsets/ |
+--------------------------+----------------------------+
8 rows in set (0.00 sec)

mysql> 
```


### 设置mysql全局的字符集
在my.cnf配置文件中添加如下配置
```
[client]
default-character-set = utf8mb4

[mysqld]
#数据库默认字符集,主流字符集支持一些特殊表情符号（特殊表情符占用4个字节）
character-set-server = utf8mb4

#数据库字符集对应一些排序等规则，注意要和character-set-server对应
collation-server = utf8mb4_general_ci

#设置client连接mysql时的字符集,防止乱码
init_connect='SET NAMES utf8mb4'
```

### 查看和修改指定数据库的字符集
1. 创建数据库时指定字符集
```
CREATE DATABASE db_name
  [[DEFAULT] CHARACTER SET character_name]
  [[DEFAULT] COLLATE collation_name];
```

2. 通过命令修改数据库字符集
```
ALTER DATABASE db_name
  [[DEFAULT] CHARACTER SET character_name]
  [[DEFAULT] COLLATE collation_name];
```
3. 查看数据的字符集

有以下三种方式:
```
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> show create database testdb;
+----------+-------------------------------------------------------------------+
| Database | Create Database                                                   |
+----------+-------------------------------------------------------------------+
| testdb   | CREATE DATABASE `testdb` /*!40100 DEFAULT CHARACTER SET latin1 */ |
+----------+-------------------------------------------------------------------+
1 row in set (0.00 sec)

mysql> select * from information_schema.schemata;
+--------------+--------------------+----------------------------+------------------------+----------+
| CATALOG_NAME | SCHEMA_NAME        | DEFAULT_CHARACTER_SET_NAME | DEFAULT_COLLATION_NAME | SQL_PATH |
+--------------+--------------------+----------------------------+------------------------+----------+
| def          | information_schema | utf8                       | utf8_general_ci        | NULL     |
| def          | mysql              | latin1                     | latin1_swedish_ci      | NULL     |
| def          | performance_schema | utf8                       | utf8_general_ci        | NULL     |
| def          | sys                | utf8                       | utf8_general_ci        | NULL     |
| def          | testdb             | latin1                     | latin1_swedish_ci      | NULL     |
+--------------+--------------------+----------------------------+------------------------+----------+
5 rows in set (0.00 sec)

mysql> use testdb
Database changed
mysql> select @@character_set_database, @@collation_database;
+--------------------------+----------------------+
| @@character_set_database | @@collation_database |
+--------------------------+----------------------+
| latin1                   | latin1_swedish_ci    |
+--------------------------+----------------------+
1 row in set (0.00 sec)

mysql> 
```

### 查看及修改表的字符集

1. 创建表时指定字符集
```
CREATE TABLE tbl_name (column_list)
  [[DEFAULT] CHARACTER SET character_name]
  [COLLATE collation_name]
```

2. 修改表的字符集
```
ALTER TABLE tbl_name
  [[DEFAULT] CHARACTER SET character_name]
  [COLLATE collation_name]
```

修改表的同时，将表中所有列的字符集也修改
```
ALTER TABLE tbl_name
  CONVERT TO CHARACTER SET character_name [COLLATION collation_name]
```

3. 查看表的字符集

有以下三种方式
```
mysql> select table_collation from information_schema.tables where table_schema = 'testdb' and table_name = 'test_tbl';
+-------------------+
| table_collation   |
+-------------------+
| latin1_swedish_ci |
+-------------------+
1 row in set (0.00 sec)

mysql> show table status from testdb where name='test_tbl' \G;
*************************** 1. row ***************************
           Name: test_tbl
         Engine: InnoDB
        Version: 10
     Row_format: Dynamic
           Rows: 0
 Avg_row_length: 0
    Data_length: 16384
Max_data_length: 0
   Index_length: 0
      Data_free: 0
 Auto_increment: NULL
    Create_time: 2018-05-20 13:37:45
    Update_time: NULL
     Check_time: NULL
      Collation: latin1_swedish_ci
       Checksum: NULL
 Create_options: 
        Comment: 
1 row in set (0.01 sec)

ERROR: 
No query specified

mysql> use testdb
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> show create table test_tbl;
+----------+----------------------------------------------------------------------------------------------------------------------------------+
| Table    | Create Table                                                                                                                     |
+----------+----------------------------------------------------------------------------------------------------------------------------------+
| test_tbl | CREATE TABLE `test_tbl` (
  `id` int(11) DEFAULT NULL,
  `name` varchar(255) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1 |
+----------+----------------------------------------------------------------------------------------------------------------------------------+
1 row in set (0.00 sec)

mysql> 
```

### 查看及修改表中指定列的字符集

1. 新增列时设置字符集
```
ALTER TABLE tbl_name 
  ADD COLUMN column_name column_type(len) 
  CHARACTER SET character_name [COLLATION collation_name];
```

2. 修改列的字符集
```
ALTER TABLE tbl_name 
  CHANGE c_name c_name c_type(len) 
  CHARACTER SET character_name [COLLATION collation_name] 
```

3. 查看列的字符集
```
mysql> select column_name, character_set_name, collation_name from information_schema.columns where table_schema = 'testdb' and table_name = 'test_tbl';
+-------------+--------------------+-----------------+
| column_name | character_set_name | collation_name  |
+-------------+--------------------+-----------------+
| id          | NULL               | NULL            |
| name        | utf8               | utf8_general_ci |
| addr        | utf8               | utf8_general_ci |
| email       | utf8               | utf8_general_ci |
+-------------+--------------------+-----------------+
4 rows in set (0.00 sec)

mysql> use testdb
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> show full columns from test_tbl;
+-------+--------------+-----------------+------+-----+---------+-------+---------------------------------+---------+
| Field | Type         | Collation       | Null | Key | Default | Extra | Privileges                      | Comment |
+-------+--------------+-----------------+------+-----+---------+-------+---------------------------------+---------+
| id    | int(11)      | NULL            | YES  |     | NULL    |       | select,insert,update,references |         |
| name  | varchar(255) | utf8_general_ci | YES  |     | NULL    |       | select,insert,update,references |         |
| addr  | varchar(255) | utf8_general_ci | YES  |     | NULL    |       | select,insert,update,references |         |
| email | varchar(255) | utf8_general_ci | YES  |     | NULL    |       | select,insert,update,references |         |
+-------+--------------+-----------------+------+-----+---------+-------+---------------------------------+---------+
4 rows in set (0.00 sec)

mysql> 
```