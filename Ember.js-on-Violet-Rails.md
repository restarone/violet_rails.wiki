# Ember Development guide
Ember support is still experimental: https://github.com/restarone/violet_rails/pull/371
To see your ember.js app visit `http://lvh.me:5250/app/`

## Setup
For first time setup run: 
``` bash
docker-compose run --rm solutions_app rake ember:install && docker-compose run --rm solutions_app rake ember:compile
```
