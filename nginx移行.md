~[bokkoさんのを参考に](https://github.com/catatsuy/isucon8-qualifier/blob/master/nginx-build/build.sh)して、必要なモジュールを一緒にビルドする~

- デフォルトでは `/etc/nginx/conf.d/default.conf` を読み込んでいるため、welcome nginx的なページにリダイレクトされてしまうためそれを消す