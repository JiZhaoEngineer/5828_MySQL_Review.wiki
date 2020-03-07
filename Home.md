# MySQL
<img src="https://github.com/JiZhaoEngineer/5828_MySQL_Review/blob/master/mysql_review_image/MySQL_logo_logotype-700x413.png" width="350" height="206" align="bottom" />

#### 1. Introduction
 MySQL is an open-source relational database management system (RDMS) which is largely used on the web applications, for example,  PHP and APACHE web server. You can query, add, remove, or access data with the help of MySQL.
> ###### SQL vs MySQL
> - Structured Query Language (**SQL**) is a language that is created to manage relational databases. You can add, retrieve, remove, or access data within a particular database with the help of SQL.
> - MySQL, on the other hand, is an open-source software which is based on the SQL language. 
> cite from [SQL vs. MySQL](https://mythemeshop.com/)         
----
#### 2. Install
1. Mac
	1. [Download MySQL server](https://dev.mysql.com/downloads/mysql/) and choose macOS
	2. [Down load MySQL workbench](https://dev.mysql.com/downloads/workbench/). Graphical tool that connect to the server and manage the database
2. Windows
	1. [Download MySQL server](https://dev.mysql.com/downloads/mysql/) and choose Microsoft Windows. 
	2. MySQL workbench will be installed by default.
----
#### 3. Data Manipulation
You can manage your data from workbench. You can also manage the data using linix commands. The following will be some linux commands to help you manage your data.
##### 3.1 Database
```
	# check you databases
	mysql> show databases;
	# create and remove data
	mysql> create database <database_name>;
	mysql> drop database <database_name>;
	# choose a database
	mysql> use <database_name>;
```
| Commands |   Image  |
| -------- | -------- |
| create database | <img src="https://github.com/JiZhaoEngineer/5828_MySQL_Review/blob/master/mysql_review_image/3-create%20%26%20show%20databases.png" width = "300" height = "260" />|
| remove database | <img src="https://github.com/JiZhaoEngineer/5828_MySQL_Review/blob/master/mysql_review_image/4-drop%20%26%20show.png" width = "260" height = "260"/>|

<img src="https://github.com/JiZhaoEngineer/5828_MySQL_Review/blob/master/mysql_review_image/3-create%20%26%20show%20databases.png" width = "300" height = "260" /><img src="https://github.com/JiZhaoEngineer/5828_MySQL_Review/blob/master/mysql_review_image/4-drop%20%26%20show.png" width = "260" height = "260"/>
> create database&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;remove database


***
##### 3.2 Table
Table is under database. If you want to manage your data, you need to use table.
```
	# create table
	mysql> create table <table_name>;
	# remove table
	mysql>  drop table <table_name>;
	# rename table
	mysql>  rename table <old_name> to <new_name>;
```
<img src="https://github.com/JiZhaoEngineer/5828_MySQL_Review/blob/master/mysql_review_image/7-create%20%26%20show%20tables.png" width = "250" height = "200" /><img src="https://github.com/JiZhaoEngineer/5828_MySQL_Review/blob/master/mysql_review_image/8-drop%20%26%20show%20tables.png" width = "200" height = "200"/> <img src="https://github.com/JiZhaoEngineer/5828_MySQL_Review/blob/master/mysql_review_image/9-rename%20%26%20show%20tables.png" width = "250" height = "200" />
> create table&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;remove table&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rename table

Now let's do some manipulate on data.
##### 3.3 Insert data
```
	# Insert values and check table 
	mysql> insert into  <table_name> values
	mysql> select * from <table_name>;
```
<img src="https://github.com/JiZhaoEngineer/5828_MySQL_Review/blob/master/mysql_review_image/10-insert%20and%20select%20to:from%20table.png" width = "250" height = "200" />
----
> insert values to table
----
##### 3.4 Remove data
```
	# Removing all data from table
	mysql>  truncate <table_name>; 
```
<img src="https://github.com/JiZhaoEngineer/5828_MySQL_Review/blob/master/mysql_review_image/11-truncate%20%26%20show%20tables.png" width = "250" height = "200" />
----
```
        truncate vs delete
        1. truncate: The TRUNCATE TABLE statement removes all the rows from a table, but the table structure and         its columns, constraints, indexes, and so on remain intact.
        2. Delete: DELETE lets you filter which rows to be deleted based upon an optional WHERE clause, whereas TRUNCATE TABLE doesn't support WHERE clause it just removes all the rows.
        > cite from [sql_tutorial](https://www.tutorialrepublic.com/sql-tutorial/sql-truncate-table-statement.php)
```
----
#### 4. References








Author: Ji Zhao (Team 7)