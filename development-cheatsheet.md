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
