# Deploying to Heroku
## Prep the local repo
Clone the repository and add the heroku remote origin
``` bash
git clone git@github.com:restarone/violet_rails.git
# if you don't have a remote origin, you can run: 
heroku create
# if you have an existing remote origin then connect it like this: 
heroku git:remote -a your-app-here
```
Push to heroku 
``` bash
git push heroku master
```