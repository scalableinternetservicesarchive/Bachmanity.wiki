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
 - run the elastic beanstalk deployment 
```
eb deploy --profile cs291
```