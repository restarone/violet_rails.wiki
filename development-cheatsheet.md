### Running the app

If you are running parts of the app outside of docker (ie; capistrano deploy), you will need to stub out your own postgres db connection in database.yml: 
``` yml
development:
  <<: *default


  host: localhost
  port: 5432
  database: solutions_development
  username: postgres
  password: postgres
```


Env variables, set these in .env.development / .env.test
``` bash
RAILS_ENV=development
DATABASE_HOST=solutions_db
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=password
DATABASE_NAME=r_solutions_development
DATABASE_PORT=5432
APP_HOST=lvh.me:5250
REDIS_URL=redis://solutions_redis:6379/12
```
build the project
```  bash
docker-compose build
docker-compose up
docker attach solutions_app
```
create the database
```  bash
docker-compose run --rm solutions_app rails db:create
docker-compose run --rm solutions_app rails db:migrate
docker-compose run --rm solutions_app rails db:seed
```
teardown, further reading: https://stackoverflow.com/questions/34658836/docker-is-in-volume-in-use-but-there-arent-any-docker-containers
``` bash
docker-compose stop solutions_app \                                                                                                                                                              
&& docker-compose rm -f solutions_app \
&& docker-compose build \
&& docker-compose up -d solutions_app
```
running a console
``` bash
docker-compose run --rm solutions_app rails c
```
running the test suite
``` bash
docker-compose run --rm solutions_test rails test
# or
./run_tests.sh
```
### Deploying the app
clear assets from docker
``` bash
docker-compose run --rm solutions_app rails assets:clobber
```
deploy to environment
``` bash
BRANCH=branch bundle exec cap staging deploy
```
### cleaning out the staging database
connect to psql
``` bash
psql -h ec2-3-83-199-128.compute-1.amazonaws.com -p 5432 -d postgres -U postgres
```
kill existing connections
``` bash
REVOKE CONNECT ON DATABASE violet_staging FROM public;

SELECT pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname = 'violet_staging';
```
