### Running the app
build the project
```  bash
docker-compose build
docker-compose up
docker attach solutions_app
```
teardown 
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
