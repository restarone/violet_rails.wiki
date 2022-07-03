# What is a Violet Rails API plugin? 
To understand what a plugin is, please see more on the [API system](https://github.com/restarone/violet_rails/wiki/API:-Entities,-Form-Rendering,-Interfaces-and-Actions)

## subdomain/events V1
Subdomain events version 1 is a service that uses the subdomain/event API Namespace to: 

1. Save events that happen on a subdomain (eg: email recieved, forum thread/post created etc)
2. Trigger events based on the above events

### installation
To install, simply create the API Namespace object as you [see here](https://github.com/restarone/violet_rails/blob/master/db/migrate/20220420153229_add_plugin_subdomain_events_to_api.rb). This can be done through the web console: 


For your convenience the following one liner has been created: 
``` ruby
Apartment::Tenant.switch('schema'){ ApiNamespace.create!(name: 'subdomain/event',slug: 'subdomain_events',version: 1,requires_authentication: true,namespace_type: 'create-read-update-delete',properties: {    model_definition: {record_id: {type: "integer",validations: {allow_blank: false,primary_key: true,unique: true}},record_type: {type: "string",validations: {allow_blank: false}}}}) }
```

### examples
#### The action workflow
![Screenshot from 2022-05-01 11-56-01](https://user-images.githubusercontent.com/35935196/166154016-2b1ce5d8-9b9c-4105-8c87-c9913192415c.png)

#### Hooking into the action lifecycle

![Screenshot from 2022-07-03 17-23-15](https://user-images.githubusercontent.com/35935196/177057886-f3ec1a3f-7466-42c4-8802-af6eabd72c21.png)

Since the create action is fired on the subdomain/events namespace, we can use it to talk to external services and do a variety of things. See here for an on how to [send a message to discord](https://github.com/restarone/violet_rails/wiki/API:-Entities,-Form-Rendering,-Interfaces-and-Actions#example-discord-bot) 
