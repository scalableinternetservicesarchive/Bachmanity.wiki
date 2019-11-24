NOTE: use LocustSpeedTestBox for speed testing

```
# spawns using t2.micro instances, scale = 2
eb create -db.engine postgres -db.i db.m4.xlarge -db.user u --envvars SECRET_KEY_BASE=Hooli -i t2.micro --scale 
[1,2,4,8,16] Bachmanity-Horizontal

# vertical scaling
eb create -db.engine postgres -db.i db.m4.xlarge -db.user u --envvars SECRET_KEY_BASE=Hooli -i [t2.micro, t2.large	, t2.xlarge, t2.2xlarge, c5.4xlarge, c5.9xlarge] --single Bachmanity-Vertical
```
