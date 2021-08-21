# Running the app
## Set ENV variables
View the latest [Github CI configuration file](https://github.com/restarone/violet_rails/blob/master/ci_env.cfg), and use that as a baseline.
Create 2 files to set the variables at the application root called `.env.development` / `.env.test`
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
## build the project
```  bash
docker-compose build
docker-compose up
docker attach solutions_app
```
## create the database
```  bash
docker-compose run --rm solutions_app rails db:create
docker-compose run --rm solutions_app rails db:migrate
docker-compose run --rm solutions_app rails db:seed
```
## Precompile assets 
``` bash
docker-compose run --rm solutions_app rails assets:precompile
```
## create your user and subdomain
after setting up your app, follow the instructions here to set up your user account and first subdomain: https://github.com/restarone/violet_rails/wiki/First-time-setup-script-(after-deployment---after-setting-up-dev-environment)

## visit the app
visit `lvh.me:5250` or `localhost:5250` to see your app! Once you start creating different subdomains, you will be able to access them under `yoursubdomain.lvh.me:5250`
## common commands 
running a console
``` bash
docker-compose run --rm solutions_app rails c
```
running the test suite
``` bash
docker-compose run --rm solutions_test rails test
# or
./run_tests.sh
# to run a single test 
docker-compose run --rm solutions_test rails test path/to/test
```
## Clean up (gem cache clear)
teardown, further reading: https://stackoverflow.com/questions/34658836/docker-is-in-volume-in-use-but-there-arent-any-docker-containers
``` bash
docker-compose stop solutions_app \                                                                                                                                                              
&& docker-compose rm -f solutions_app \
&& docker-compose build \
&& docker-compose up -d solutions_app
```
## Web console stuff
To view application routes: 
visit `http://somesubdomain.lvh.me:5250/rails/info/routes`

## Staging deployment cheatsheet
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
### Useful capistrano deploy commands
If you are running parts of the app outside of docker (ie; capistrano deploy), you will need to stub out your own postgres db connection in database.yml like this: 
``` yml
development:
  <<: *default
  host: localhost
  port: 5432
  database: solutions_development
  username: postgres
  password: postgres
```
clear assets from docker
``` bash
docker-compose run --rm solutions_app rails assets:clobber
```
deploy to environment
``` bash
BRANCH=branch bundle exec cap staging deploy
```