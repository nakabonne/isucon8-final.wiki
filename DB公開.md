## mysql

#### DBサーバーのport3306を開ける
同ネットワーク内なら関係なさそう

#### DBサーバーのmysqlに外部ホストから接続できるようにする（[参考](http://ext.omo3.com/linux/mysql_host.html)）
```sql
mysql -uroot -- rootで入る

grant all privileges on 許可するDB名.* to ユーザー名@"許可する内部IP" identified by 'hoge' with grant option;

FLUSH PRIVILEGES;
```
#### 必要に応じてpasswordの更新をする

```sql
set password for 'isucon'@'172.17.223.1' = password('パスワード');
```

#### appサーバー

```sh
sudo mysql -u ユーザー名 -p パスワード -h DBサーバーのIP DB名
```

## redis

[参考](https://stackoverflow.com/questions/19091087/open-redis-port-for-remote-connections)
