## Redmineの環境構築

### サーバーとOS
* クラウド（Google Cloud Platform）上に仮想マシンを構築（f-microインスタンスで無料）
    * メモリ：0.6GB、HDD：30GB
* OSイメージはCent OS7

[（参考）](https://blog.apar.jp/web/6966/)

## インストール手順
* SSHで仮想マシンにアクセス[（参考）](https://cloud.google.com/compute/docs/instances/connecting-to-instance?hl=ja)
* 【su -】rootでログイン　 ※初回のみ【sudo passwd root】でrootアカウントのパスワードを設定
* [ここ](http://blog.redmine.jp/articles/3_4/install/centos/)を参考にコマンドを実行していく
    * 【bundle install】においてMySql2のビルドでエラーが発生→【yum install mysql-devel】で解決
    * 【passenger-install-apache2-module --auto --languages ruby】でメモリリーク→一時的にスケールアップ

## Slackへの通知設定
* [WebhookのURL取得](https://qiita.com/vmmhypervisor/items/18c99624a84df8b31008)
* [Redmine/Slack設定](https://qiita.com/yuji0602/items/9ee2fe6620da5f36efc9)