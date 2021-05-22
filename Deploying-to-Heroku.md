View the demo app here: https://violet-rails.herokuapp.com/
## Prep the local repo and push to heroku
Clone the repository and add the heroku remote origin
``` bash
git clone git@github.com:restarone/violet_rails.git
# if you don't have a remote origin, you can run: 
heroku create
# if you have an existing heroku remote origin then connect it: 
heroku git:remote -a your-app-here
```
Then login to heroku and provision a postgres database and redis-to-go for the app manually: 
https://elements.heroku.com/addons/heroku-postgresql
https://elements.heroku.com/addons/redistogo

Push to heroku 
``` bash
git push heroku master
```
login to the heroku console and set your environment variables, you will need to set all of these to the appropriate values to get full functionality. Here are all the relevant configurations variables for Heroku
``` bash
APP_HOST=example.com
MAILGUN_API_KEY=foo
MAILGUN_INGRESS_SIGNING_KEY=foo
AWS_ACCESS_KEY_ID=foo
AWS_SECRET_ACCESS_KEY=foo
AWS_REGION=us-east-1
AWS_BUCKET=example.com
REDIS_URL=REDISTOGO_URL
```
make sure to copy the REDISTOGO_URL (this is immutable in heroku) as the REDIS_URL
## setup the application and your root account
migrate the database on heroku: 
``` bash
heroku run rake db:migrate 
```
to bootstrap the stubbed landing page for the domain, first jump into the rails console on the app by running: 
``` bash
heroku console 
```
then run the generators that will create the root subdomain (for the domain apex) and the stubbed landing page
``` ruby
Subdomain.unsafe_bootstrap_root_domain
Subdomain.unsafe_bootstrap_www_subdomain
```
Visit the URL for your heroku app and you will see the message "Hello from public"
Now to set your root account, make sure you're in a heroku console session and run the following: 
``` bash
User.create!(email: 'youremail@example.com', password: 'password-here', password_confirmation: 'password-here', global_admin: true, confirmed_at: Time.now, can_edit_users: true)
```
this will grant you permissions for managing subdomains with your domain and inviting other users/editing permissions

## At this point, most things should work
You will need to setup storage next, for that we will configure AWS S3 like this: 
### AWS IAM setup
We will create a user with programmatic access and not grant any permissions to that user. Make sure to download the credentials 
![Screenshot from 2021-05-21 16-34-04](https://user-images.githubusercontent.com/35935196/119196204-ce3ba780-ba53-11eb-8743-0d514e32bea6.png)
Next we navigate to policies and create a policy that we can attach directly (so the programmatic user will ONLY have access to this specific S3 bucket)
![Screenshot from 2021-05-21 16-34-57](https://user-images.githubusercontent.com/35935196/119196310-f3c8b100-ba53-11eb-883c-6f6cdc8ede40.png)
Create a customer managed policy with the following configuration (replace example.com with the name of your bucket-- which you will create later), give it a name you can quickly lookup later: 
``` json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::example.com"
        },
        {
            "Action": "s3:*",
            "Effect": "Allow",
            "Resource": [
                "arn:aws:s3:::example.com",
                "arn:aws:s3:::example.com/*"
            ]
        }
    ]
}
```
Next, attach that policy directly to the user (by searching for it, because its customer managed): 

![Screenshot from 2021-05-21 16-40-36](https://user-images.githubusercontent.com/35935196/119197109-4060bc00-ba55-11eb-9828-b4d87474ac38.png)
Once the policy is attached (feel free to use the policy simulator to test if it works) hop over to S3.
### AWS S3 setup
create a bucket with the name you provided before (for me its example.com). Navigate to the permissions tab on the bucket and click on CORS configuration:
![Screenshot from 2021-05-21 16-36-32](https://user-images.githubusercontent.com/35935196/119197402-ab11f780-ba55-11eb-987c-f874d336d72e.png)
Set the following CORS config (allow all origins) and click save. 
``` json
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "PUT",
            "POST",
            "DELETE"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": []
    }
]
```
Hopefully everything is correctly set and your user is able to programmatically access that specific S3 bucket (and limited only to that one). 
Now go to Heroku and set the following variables related to S3: 

```bash
AWS_ACCESS_KEY_ID=foo
AWS_SECRET_ACCESS_KEY=foo
AWS_REGION=us-east-1
AWS_BUCKET=example.com
```
To test if storage works, login to the admin panel (yourdomain.com/admin) and then click on web settings to upload a company logo/favicon: 
![Screenshot from 2021-05-21 17-02-56](https://user-images.githubusercontent.com/35935196/119197935-8a966d00-ba56-11eb-9f6c-2df6605860f3.png)