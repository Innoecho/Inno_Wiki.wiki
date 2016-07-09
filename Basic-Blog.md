# 来源

参照webpy官网教程[Basic Blog](http://webpy.org/src/blog/0.3)，按照教程创建相关文件即可

# 问题

## 安装mysql

Ubuntu - 14.04 LTS可以使用Mysql官网给出的[配置工具](http://dev.mysql.com/downloads/repo/apt/)配置APT文件后，用APT安装

    sudo apt-get update
    sudo apt-get install mysql-server-5.5

## 安装mysqldb

从[这里](https://pypi.python.org/pypi/MySQL-python/1.2.5)下载zip文件后

    tar xfz MySQL-python-1.2.5.tar.gz
    cd MySQL-python-1.2.5
    python setup.py build
    sudo python setup.py install

## 创建数据库

命令行执行以下操作：

进入mysql：

    mysql -u root -p

创建数据库（此时已经进入mysql命令行，**切记命令之后的分号**）：

    create database blog;

退出mysql：

    exit

导入数据库配置文件：

    mysql -h localhost -u root -p blog < schema.sql

此时运行web应用

    python blog.py

就可以在localhost:8080创建简易博客

## 额外

mysql环境下常用命令（**同样切记分号**）：

### 数据库操作

显示所有数据库

    show databases;

创建数据库

    create database test;

连接数据库

    use test;

查看当前使用的数据库

    select database();

当前数据库包含的表信息

    show tables;

删除数据库

    drop database test;

### 表操作(**操作之前使用“use <数据库名>”应连接某个数据库**)

建表

    create table <表名> (<字段名 1> <类型 1> [,..<字段名 n> <类型 n>]);

获取表结构

    desc <表名>

删除表

    drop table <表名>

插入数据

    insert into <表名> [(<字段名 1>[,...<字段名 n>])] values (值1)[,(值n)]

查询数据

    mysql> select * from <表名>;

删除表中数据

    delete from <表名> where 表达式

修改表中数据

    update <表名> set 字段=新值,... where 条件

### 数据库导入导出

从数据库导出数据库文件

导出所有数据库

    mysqldump -u [数据库用户名] -p -A > [备份文件的保存路径]

导出数据和数据结构

    mysqldump -u [数据库用户名] -p [要备份的数据库名称] > [备份文件的保存路径]

只导出数据不导出数据结构

    mysqldump -u [数据库用户名] -p -t [要备份的数据库名称] > [备份文件的保存路径]

从外部文件导入数据库中

    mysql -u root –p < [备份文件的保存路径]
    