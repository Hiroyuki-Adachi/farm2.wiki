# 初期導入

1. OSはLinux系で開発したが、Railsが動作すれば他でも問題なく動作すると思う。開発には Ubuntu または Debian(WSL)を使用している。
2. ruby のセットアップを行う。開発には、2.3を使用しているが、Rails4.2が動作すれば問題ない。たぶん。
3. DBMSには、postgresqlを使用しているので導入を行う。開発は9.4を使用しているが少々古くても問題ない。たぶん。
4. git をインストールする。
5. アプリを取り込む

    ```
    $ git clone git://Hiroyuki-Adachi/farm2.git
    $ bundle install
    ```

6. config/database.yml を環境に合わせ書き換え、テストを実行してみる。

    ```
    $ bundle exec rake db:create
    $ bundle exec rake test
    ```

7. テストが通ったら development モードで実際に動作させてみる。seedによる初期データでは、ID:system/PW:systemが初期アカウントとなっている。

    ```
    $ bundle exec rake db:migrate RAILS_ENV=development
    $ bundle exec rake db:seed
    $ bundle exec rails s -b 0.0.0.0
    ```

8. (作業者などの)初期データを投入。