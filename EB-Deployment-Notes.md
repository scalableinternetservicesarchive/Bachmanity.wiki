```
# spawns using t2.micro instances, scale = 2
eb create -db.engine postgres -db.i db.t2.micro -db.user u --envvars SECRET_KEY_BASE=Hooli -i t2.micro --scale 2 Bachmanity-Gareth
```