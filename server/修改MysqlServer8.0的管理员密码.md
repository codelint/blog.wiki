```bash
# 获得管理员权限
password="1234"
sudo -s
# 免密登陆
sudo sed -i.orig '$askip-grant-tables' /etc/my.conf
sudo service mysql restart
# 设置root密码为空
echo "update user set authentication_string='' where user='root';" | mysql -uroot -p mysql
# 恢复密码设置
sudo mv /etc/my.conf{.orig,}
service mysql restart
# 重置root密码
echo "ALTER USER 'root'@'localhost' IDENTIFIED BY '$password';" | mysql -uroot -p mysql
exit
# 测试
mysql -uroot -p$password
```

## 参考

* https://blog.csdn.net/qq_43342301/article/details/91288891 : Mysql8.0以上重置初始密码的方法

