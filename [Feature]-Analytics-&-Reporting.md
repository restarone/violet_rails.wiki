# Analytics
Violet Rails bundles the definitive & battle-tested :tm:  first-party analytics gem for Rails: https://github.com/ankane/ahoy

It is able to visualize and query analytics data: 

![Screenshot from 2022-05-28 10-06-23](https://user-images.githubusercontent.com/35935196/170828949-8aaa020e-28fa-49df-9255-f434136c8ef4.png)

and show analytics events grouped by name: 
![Screenshot from 2022-05-28 10-06-40](https://user-images.githubusercontent.com/35935196/170828964-8506ccd7-2614-4b12-9d7c-78eb07c25e60.png)



To track custom events in the CMS, simply call `ahoy` in a script tag or in your javascript layout: 
``` javascript
ahoy.track("My second event", {language: "JavaScript"});
```
and it will show up as a custom event
![image](https://user-images.githubusercontent.com/25191509/169423704-d63b9f86-472d-4abb-8421-6c8446e9658c.png)

see demo video here: https://user-images.githubusercontent.com/25191509/169423339-76a21a86-eed8-4999-bce8-28fa48da326f.mp4

All analytics can be queried via GraphQL. See here for usage: https://github.com/restarone/violet_rails/blob/master/test/controllers/graphql_controller_test.rb 

#Reporting
A periodic report delivered to you containing stats from your app.
## Setup
### Recipients
Select the users you want to have access to this feature and make sure Deliver Analytics Report is checked. 
![user-config](https://user-images.githubusercontent.com/35935196/135714210-0c2e2fa7-0b44-476b-b8fb-7c324f4c082b.png)
### Report Frequency
Next select how often you want to see a report by navigating to Admin -> Web Settings. This will send the report periodically to the users you have selected
![subdomain-config](https://user-images.githubusercontent.com/35935196/135714231-e682ee63-064b-4554-8e8d-d39f1dea8b3f.png)