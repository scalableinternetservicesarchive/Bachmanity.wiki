# Put Useful Commands here
 - build and run the docker images locally
```
docker-compose down
docker-compose build 
docker-compose up
```

 - migrate the production DB
```bash
docker-compose up -d pg
docker-compose run bachmanity-server rails db:migrate RAILS_ENV=production
docker-compose down 
```

## Elastic Beanstalk
 - create the initial deployment
```
eb create -db.engine postgres -db.i db.t2.micro -db.user u --envvars SECRET_KEY_BASE=Hooli --single Bachmanity
```
 - run the elastic beanstalk deployment 
```
eb deploy --profile cs291
```

## Tsung
- start Tsung, deployed at http://localhost:8091
```
tsung -kf tsimple.xml start
```
- user manual for Tsung here: http://tsung.erlang-projects.org/user_manual-current.html
