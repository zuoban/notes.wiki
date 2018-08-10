# mysql
## 安装
### 1.查看 Linux 发行版本
```
cat /etc/redhat-release
```
### 2.下载并安装MySQL官方的Yum Repository
根据Linux发行版本（CentOS、Fedora都属于红帽系），从[mysql官方](http://dev.mysql.com/downloads/repo/yum/)获取Yum Repository。
```
wget -i http://dev.mysql.com/get/mysql57-community-release-el7-7.noarch.rpm
yum -y install mysql57-community-release-el7-7.noarch.rpm
```

### 3. 安装MySQL数据库的服务器版本
```
yum -y install mysql-community-server
```

### 4. 启动数据库
```
# 启动服务
systemctl start  mysqld.service
# 查看服务运行状态
systemctl status mysqld.service
```


### 5. 获取初始密码
```
grep "password" /var/log/mysqld.log
```

### 6. 修改root用户密码
```
mysql -uroot -p
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new password';
```

## 常见问题
### 1. ERROR 1819 (HY000): 
`Your password does not satisfy the current policy requirements`

validate_password_policy有以下取值：



Policy |	Tests Performed
--|--
0 or LOW	|Length
1 or MEDIUM	|Length; numeric, lowercase/uppercase, and special characters
2 or STRONG |	Length; numeric, lowercase/uppercase, and special characters; dictionary file
默认是1，即MEDIUM，所以刚开始设置的密码必须符合长度，且必须含有数字，小写或大写字母，特殊字符。

有时候，只是为了自己测试，不想密码设置得那么复杂，譬如说，我只想设置root的密码为123456。

必须修改两个全局参数：

首先，修改validate_password_policy参数的值
```
mysql> set global validate_password_policy=0;
```
```
mysql> select @@validate_password_length;
+----------------------------+
| @@validate_password_length |
+----------------------------+
|                          8 |
+----------------------------+
row in set (0.00 sec)

 set global validate_password_length=4;
```


## 导入导出数据
### 1.导出
```
mysqldump db_name > backup-file.sql
```
### 2.导入 

```
mysql -u username -p database_name < file.sql

mysql> use db_name;
mysql> source backup-file.sql;
```

## 创建数据库
```sql
CREATE DATABASE `mydb` CHARACTER SET utf8 COLLATE utf8_general_ci;
GRANT ALL ON `mydb`.* TO `username`@localhost IDENTIFIED BY 'password';
FLUSH PRIVILEGES;
```