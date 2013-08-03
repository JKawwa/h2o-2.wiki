```
$ ssh -i ~/0xdata/keys/0xdata_Big.pem ubuntu@50.18.104.66

$ cd /ebs/xvdf1/ubuntu/h2odocs-website
$ make clean
$ make
$ sudo mv /var/www/0xdata-website-files some-backup-place
$ make deploy
```
