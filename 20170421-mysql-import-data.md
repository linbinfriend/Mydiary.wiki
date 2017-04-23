### mysql 
mysql -u root -p 
### 如何导入数据
可以通过mysql workbench导入，可识别excel中的标题栏，自动生成字段。\
**注意：先保存为csv文件，然后保留非常小的数据集，在选择行分割的时候，一定要定制下，否则总是提示too long,估计是将所有行标题看成是一行了。**
```
mysql> load data local infile "/Users/XXXX/Documents/1.csv"  into table incident  fields terminated by ',';
Query OK, 135661 rows affected, 65535 warnings (3.37 sec)
Records: 135661  Deleted: 0  Skipped: 0  Warnings: 111421

mysql> load data local infile "/Users/XXXX/Documents/1.csv"  into table incident character set utf8  fields terminated by ',';
Query OK, 135661 rows affected, 65535 warnings (3.37 sec)
Records: 135661  Deleted: 0  Skipped: 0  Warnings: 111421```
```
中文出现乱码

***

http://www.cnblogs.com/haoliansheng/p/6294404.html
1. 登陆mysql
2. use testdb
3. 执行导入语句
LOAD DATA LOCAL INFILE 'd://exportedtest2.csv' INTO TABLE usertable fields terminated by ",";
出现乱码的解决办法：
把要导入的文件用记事本打开,然后另存为utf-8
建立mysql 数据库和表  编码也是utf-8
另外链接mysql的时候，请使用mysql --user=user --password=pass --default-character-set=utf8 进行连接
然后导入应该可以了

4，修改mysql配置文件my.cnf

sudo cp /usr/local/mysql/support-files/my-default.cnf /etc/my.cnf
sudo vi /etc/my.cnf

=======================
sh-3.2# ls
magic			mysql-log-rotate	mysqld_multi.server
my-default.cnf		mysql.server
sh-3.2# cd ..
sh-3.2# ls
COPYING		data		include		share
README		docs		lib		support-files
bin		etc		man
sh-3.2# cd etc
sh-3.2# ls
my.cnf
sh-3.2# pwd
/usr/local/mysql/etc
sh-3.2# vi my.cnf
======================

[client]部分加入：
default-character-set=utf8
[mysqld]部分加入：
character-set-server=utf8

 修改完毕之后再启动mysql

5，检查结果：

mysql> show variables like '%char%';
+--------------------------+--------------------------------------------------------+
| Variable_name            | Value                                                  |
+--------------------------+--------------------------------------------------------+
| character_set_client     | utf8                                                   |
| character_set_connection | utf8                                                   |
| character_set_database   | utf8                                                   |
| character_set_filesystem | binary                                                 |
| character_set_results    | utf8                                                   |
| character_set_server     | utf8                                                   |
| character_set_system     | utf8                                                   |
| character_sets_dir       | /usr/local/mysql-5.5.23-osx10.6-x86_64/share/charsets/ |
+--------------------------+--------------------------------------------------------+
8 rows in set (0.00 sec)

