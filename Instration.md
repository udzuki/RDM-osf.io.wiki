# OSFをローカルで起動

https://github.com/RCOSDP/RDM-osf.io/blob/nii-mergework-201802/README-docker-compose.md

## docker-sync のインストール

> Mac: $ gem install docker-sync

`sudo` が必要。 `You don't have write permissions for the /usr/bin directory.` が出た場合、 `-n /usr/local/bin` オプションが必要。

```
$ sudo gem install docker-sync -n /usr/local/bin
```

## リモートデバッグ問題

> OPTIONAL (uncomment the below lines if you will use remote debugging) Environment variables (incl. remote debugging)

このコメントを外すと立ち上がらない（要調査）