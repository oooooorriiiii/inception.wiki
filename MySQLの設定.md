# MySQL
## 参考資料
[Docker Official Image packaging for MariaDB - GitHub](https://github.com/MariaDB/mariadb-docker)

## 説明

WordPressを使用したブログの構築には，MySQLデータベースを使用することが多いです。MySQLデータベースを使用する場合，データベースのユーザの設定は次のようにすることが一般的です。

### データベースを作成する
まず，WordPress用のデータベースを作成します。このデータベースには，WordPressの記事やユーザー情報などが保存されます。

### ユーザーを作成する
次に，WordPress用のデータベースに接続するためのユーザーを作成します。このユーザーには，WordPress用のデータベースへの接続権限が付与されます。

### ユーザーの権限を設定する
作成したユーザーに対して，WordPress用のデータベースに対して必要な権限を付与します。例えば，データベース内のテーブルの作成やデータの挿入などが必要な場合は，それらの権限を付与します。これらの権限は，MySQLのGRANT文を使用して設定することができます。

例えば，WordPress用のデータベースに対して，全ての権限を持つユーザーを作成する場合は，次のように設定します。

```sql
 GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wordpress_user'@'localhost' IDENTIFIED BY 'password';
```

このようにすることで，WordPress用のデータベースのユーザーを作成し，必要な権限を付与することができます。

また，設定後は，必ずMySQLのFLUSH PRIVILEGES文を実行して，権限の変更を反映させるようにしましょう。

```sql
 FLUSH PRIVILEGES;
```

これらの設定を行うことで，WordPressとMySQLデータベースを使用したブログの構築時のデータベースのユーザー設定を行うことができます。


一時ファイルを使用したMariaDBのセットアップ方法は次のようになります。

### 一時ファイルを作成する
まず，システムに一時的なファイルを作成します。この一時ファイルは，MariaDBの初期設定情報を保存するために使用します。

LinuxやUNIX系のOSでは，mktempコマンドを使用することで，一時ファイルを作成することができます。例えば，次のようにして一時ファイルを作成することができます。

```sh
$ tfile=`mktemp`
```
### 一時ファイルに設定情報を記述する
次に，作成した一時ファイルにMariaDBの初期設定情報を記述します。この設定情報には，MariaDBのrootユーザーのパスワードやデータベースの作成などが含まれます。

例えば，次のような内容の設定情報を一時ファイルに記述することができます。

```sql
 USE mysql;
 FLUSH PRIVILEGES;
 DROP DATABASE IF EXISTS test;
 GRANT ALL ON *.* TO 'root'@'%' IDENTIFIED BY 'password' WITH GRANT OPTION;
 GRANT ALL ON *.* TO 'root'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;
 SET PASSWORD FOR 'root'@'localhost'=PASSWORD('password');
 SET PASSWORD FOR 'root'@'%'=PASSWORD('password');
 FLUSH PRIVILEGES;
 CREATE DATABASE IF NOT EXISTS wordpress CHARACTER SET utf8 COLLATE utf8_general_ci;
 CREATE USER 'wordpress_user'@'localhost' IDENTIFIED BY 'password';
 CREATE USER 'wordpress_user'@'%' IDENTIFIED BY 'password';
 GRANT ALL PRIVILEGES ON *.* TO 'wordpress_user'@'localhost';
 GRANT ALL PRIVILEGES ON *.* TO 'wordpress_user'@'%';
 FLUSH PRIVILEGES;
```

このようにして作成した一時ファイルに，MariaDBの初期設定情報を記述することができます。

### 一時ファイルを使用してMariaDBを起動する
最後に，作成した一時ファイルを使用してMariaDBを起動します。MariaDBを起動する際に，一時ファイルを指定することで，その中に記述された設定情報が反映されます。

例えば，次のようにしてMariaDBを起動することができます。

```sh
$ /usr/bin/mysqld --user=mysql --bootstrap < $tfile
```
このようにして，一時ファイルを使用したMariaDBのセットアップができます。