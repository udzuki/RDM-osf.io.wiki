https://github.com/RCOSDP/RDM-osf.io/blob/nii-mergework-201802/README-docker-compose.md

> Mac: $ gem install docker-sync

`sudo` is necessary. For `You don't have write permissions for the /usr/bin directory.` error, use `-n /usr/local/bin` option. That is,

```
$ sudo gem install docker-sync -n /usr/local/bin
```

> OPTIONAL (uncomment the below lines if you will use remote debugging) Environment variables (incl. remote debugging)

このコメントを外すと立ち上がらない（要調査）