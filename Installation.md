# OSFをローカルで起動

https://github.com/RCOSDP/RDM-osf.io/blob/nii-mergework-201802/README-docker-compose.md

## dockerの設定
`/host_server/user_key_info`を利用するが、もともと存在しないので`sudo mkdir -p /host_server/user_key_info`で作り、file sharingで追加する必要がある。  
cpu=2,memory≥4GBをそれぞれ割り当てる必要がある。

## 設定ファイルのコピー
`cp ./docker-compose-dist.yml ./docker-compose.override.yml` そもそも`docker-compose-dist.yml`が存在しない。
`cp ./docker-compose.linux.yml ./docker-compose.override.yml`が正しいコマンド  
これを`docker-compose up requirements mfr_requirements wb_requirements`の前に実行しないと`docker-compose run --rm web python manage.py migrate`で`manage.py`が存在しないと言われてしまう。

## docker-sync のインストール

> Mac: $ gem install docker-sync

`sudo` が必要。 `You don't have write permissions for the /usr/bin directory.` が出た場合、 `-n /usr/local/bin` オプションが必要。

```
$ sudo gem install docker-sync -n /usr/local/bin
```

## リモートデバッグ問題

> OPTIONAL (uncomment the below lines if you will use remote debugging) Environment variables (incl. remote debugging)

このコメントを外すと立ち上がらない（要調査）