# API & Data Pipeline Documentation
Violet Rails includes a flexible and powerful graph-based (JSON) object modelling framework called the API. The API consists of 5 main systems: `API Namespace`, `API Resource`, `API Action`, `API Client` and `External API Connection`

***

## Capabilities

### Define Domain entities (Namespaces)
Model your business domain. Domain Entities, also known as Namespaces are used to implement the data layer concerns like schemas, validations and inter domain entity relations (Namespace associations). For every Namespace, Violet will scaffold a REST/GraphQL API for flexible CRUD (create, read, update, delete) operations. 
<img width="1158" alt="Screen Shot 2022-04-23 at 11 26 28 AM" src="https://user-images.githubusercontent.com/35935196/164913482-c5e36035-1bc3-4bb5-9330-9cb70ee0665c.png">

### Associations
Model relational data with associations, 

<img width="1007" height="709" alt="Screenshot 2025-11-15 at 12 41 38 PM" src="https://github.com/user-attachments/assets/063bf787-039b-4ea9-b2f1-2cc5cdbd7705" />

 

### Configure Forms with client-side validations
Define your form primitives in JSON with support for: file uploads, rich text, validations and recaptcha
<img width="1158" alt="Screen Shot 2022-04-23 at 11 26 28 AM" src="https://user-images.githubusercontent.com/35935196/164943599-38c68996-f64f-498e-95dd-4df328355d77.png">
Once you define your form (backed by a model), you will see it rendered in real time
<img width="1130" alt="Screen Shot 2022-04-23 at 11 43 56 AM" src="https://user-images.githubusercontent.com/35935196/164913358-6398b9d3-e9f5-45dd-a730-2ae54e0afbf7.png">
### Render the form
Form rendering can be performed by copying and pasting the CMS helper function in your HTML (replace `1` with your specific form ID):

``` ruby
{{ cms:helper render_form, 1 }}
```

<img width="1728" alt="Screen Shot 2022-12-20 at 6 30 55 AM" src="https://user-images.githubusercontent.com/35935196/208657156-46d365fb-2cd4-4d6d-8c90-75309fd1d238.png">


### Perform actions 
a flexible strategy for performing actions like a redirect to another page when a user submits a form, to grabbing data from an external system.
<img width="1158" alt="Screen Shot 2022-04-23 at 11 29 12 AM" src="https://user-images.githubusercontent.com/35935196/164913582-f3b63b64-b287-443a-aa82-a6ae7801a21e.png">

#### HTTP API Editor example: Discord Bot!

Here's a HTTP API Editor recipe for an action that sends a message to Discord when a form is submitted:
<img width="1156" alt="Screen Shot 2022-04-23 at 11 57 16 AM" src="https://user-images.githubusercontent.com/35935196/164913671-22af92cc-ff01-4873-b96a-3a473a0d9151.png">

##### update: If you are running Violet Rails version 0.9.7+ you will need to rewrite your HTTP actions to not include the deprecated magic syntax. See more here: https://github.com/restarone/violet_rails/issues/836



### Run workflows / connect external systems to Violet Rails
To query Violet Rails from a different application, you have two options. There is a REST and GraphQL interface, both of which are available with or without authentication (if you don't use authentication you won't have write access). 
<img width="1083" alt="Screen Shot 2022-04-23 at 11 44 16 AM" src="https://user-images.githubusercontent.com/35935196/164943679-bf86d152-492c-4611-9153-520bd98dc690.png">

<img width="1117" alt="Screen Shot 2022-04-23 at 11 44 10 AM" src="https://user-images.githubusercontent.com/35935196/164943688-0291bcdc-d1b4-49a0-a973-32247b2683f4.png">

### Automation: Connecting and extracting data from external systems/API's
Using a combination of systems, Violet Rails is able to: 
1. Authenticate with any API
2. Extract information from it 

using a simple Ruby class defined in an External API Connection you can connect with any system using a cron or on-demand trigger. Below we have defaulted to `raise error` for the model, but you can define [a plain old ruby class as exemplified here](https://github.com/restarone/violet_rails/blob/master/test/fixtures/external_api_clients.yml#L37-L55)
<img width="1158" alt="Screen Shot 2022-04-23 at 11 49 06 AM" src="https://user-images.githubusercontent.com/35935196/164943725-86f56d93-0400-475d-a156-e3a9efb33ab6.png">

External API Connections are Violet's Code Executor. Use the Violet Rails hosted Ruby toolchain and bundled binaries to run workflow automation tasks using plain old Ruby code. 

## Definitions

1. `API Namespace`: This is the main object. Used to represent a resource, for example Users. It defines the data model along with any non-primitive attributes (file attachments, rich text etc) the model can have. 
<img width="1158" alt="Screen Shot 2022-04-23 at 11 26 28 AM" src="https://user-images.githubusercontent.com/35935196/164912690-913aace8-a92b-4d81-b79f-26dee8cf4ad2.png">

2. `API Resource`: An API Namespace is the recipe for an entity. API Resource represents an instance of the entity. So a given API Namespace can have many API Resources. Eg: An API Namespace named User, will have many Users represented by a list of API Resources.
<img width="1157" alt="Screen Shot 2022-04-23 at 11 26 51 AM" src="https://user-images.githubusercontent.com/35935196/164912708-b7451ed2-278a-4728-be65-daf969d396a7.png">

3. `API Action`: is an action that that is performed when an event happens on an API Namespace or API Resource. For example, you'd want an event to be triggered when a new API Resource is created under the API Namespace User. Events can consist of: sending-- an email, a web request (to an external system), redirecting and/or serving a file (if the action is triggered in a controller).
<img width="886" alt="Screen Shot 2022-04-23 at 11 22 59 AM" src="https://user-images.githubusercontent.com/35935196/164912485-933ddf0e-2701-4aca-996c-4104fa7ea1fe.png">

4. `API Client`: is the strategy for allowing external systems to access Violet Rails API data. It involves issuing a bearer token for a given API Namespace to register a client.

5. `External API Connection`: a provider agnostic strategy for connecting with external systems. Includes web request retries with exponential backoff. Define your interface and connection rules in a plain Ruby class (PORO). See [example in test](https://github.com/restarone/violet_rails/blob/master/test/fixtures/external_api_clients.yml#L27-L55) for the requirements for a valid `External API Connection Model definition`
<img width="1158" alt="Screen Shot 2022-04-23 at 11 49 06 AM" src="https://user-images.githubusercontent.com/35935196/164913332-de84b03e-dbd1-418f-a1a6-33f8ee653714.png">

## API resources list view

API resources of an API namespace are presented in a tabular format. Some columns are dynamically generated based on the properties of the API namespace.  

For `movies` API namespace below, `Tags` and `Title` are dynamically-generated columns:

![namespace-properties](https://user-images.githubusercontent.com/73725297/222608607-c5035649-bd0e-4b62-b17c-39ff83279735.PNG)

![property-columns](https://user-images.githubusercontent.com/73725297/222608639-59e204b1-211b-4dbc-bcfd-a404d10c3a9b.PNG)

## Accessing properties and non-primitive properties

To access properties, use .props[] and .properties
To access primitives, use the .properties

``` ruby
report.update(properties:{**report.properties.symbolize_keys, ssl_enabled: ssl_enabled, success:content_success})

```

to access non-primitives, use .props.

``` ruby
<img src='#{report.props['screenshot'].file_url}'/>
```

## Rendering
There API system features a powerful renderer that debuted with the launch of Nikean's Psychedelic Storytelling platform: https://nikean.org

<img width="1728" alt="Screen Shot 2023-01-11 at 1 15 13 PM" src="https://user-images.githubusercontent.com/35935196/211885680-c7a6dc8e-9b5d-4246-a916-7617f76a3fb0.png">


 * Initial Release: https://github.com/restarone/violet_rails/releases/tag/0.9.43
 * Filtering and limit added: https://github.com/restarone/violet_rails/releases/tag/0.9.44
 * Associate multiple snippets: https://github.com/restarone/violet_rails/releases/tag/0.9.65
 * Serve long lived file links: https://github.com/restarone/violet_rails/releases/tag/0.9.73

### Overview

![Blank diagram-2](https://user-images.githubusercontent.com/35935196/211888505-6f0d2cf1-dbd9-4259-a3ba-fd3c682af679.png)

The HTML Renderer is connected with the API Namespace and lets you render API Resources

#### View the render function used for scoping the data and rendering it
Create an API Namespace, or view an existing one and click on Rendering:

<img width="1728" alt="Screen Shot 2023-01-11 at 1 16 53 PM" src="https://user-images.githubusercontent.com/35935196/211889448-8d5cd10f-b636-4d99-979e-d73128ba6741.png">

Lets dissect the snippets above: 

* `{{ cms:helper api_namespace_resource_index 'story_videos', scope: { properties:  { property: value } } }}` : `api_namespace_resource_index` indicates that you will be rendering a list of API Resources. `story_videos` refers to the slug of the API Namespace you'd like to render. The `scope` object defines the scope for the API Resources that will be rendered (eg: only show `published: true` API Resources)
* `{{ cms:helper api_namespace_resource 'story_videos', scope: { properties:  { property: value } } }}` : `api_namespace_resource` indicates that you will be rendering a single API Resource (typically a #show page). The `scope` object defines the scope for the API Resources that will be rendered (eg: only show `published: true` API Resources)

#### Know which Snippet would be used for rendering data

Given an API Namespace named `story_videos`:

<img width="1158" alt="Screen Shot 2023-01-11 at 1 39 57 PM" src="https://user-images.githubusercontent.com/35935196/211890874-f4c98008-ca90-42d3-bbcb-7e2f4ef2d944.png">

we expect the system to automatically map the Snippets used for the #index and #show views to `story_videos` and `story_videos-show` respectively: 

<img width="1157" alt="Screen Shot 2023-01-11 at 1 42 03 PM" src="https://user-images.githubusercontent.com/35935196/211891117-a1d94558-a5f9-4f2d-881d-7621347f1265.png">

The #show snippet (story_videos-show) exposes `@api_resource` object so you could write ERB markup to render it however you see fit: 


<img width="1158" alt="Screen Shot 2023-01-11 at 1 44 52 PM" src="https://user-images.githubusercontent.com/35935196/211891934-f550f2dd-8f56-44f2-b167-886100a215d2.png">

The #index snippet (story_videos) exposes `@api_resources` array so you could write ERB markup to render a list of API Resources however you see fit: 


<img width="1158" alt="Screen Shot 2023-01-11 at 1 43 01 PM" src="https://user-images.githubusercontent.com/35935196/211892126-cc2c8491-439e-4276-982d-6f7927b5198a.png">

#### Bring it all together

<img width="899" alt="Screen Shot 2023-01-11 at 1 48 15 PM" src="https://user-images.githubusercontent.com/35935196/211892390-9c40920c-22d4-4d27-8485-d42e404ae5e5.png">

``` ruby
{{ cms:helper render_api_namespace_resource_index 'story_videos', scope: { properties: { published: 'true', show_in_carousels: { value: ['shorts'], option: 'PARTIAL' } } }, order: { created_at: 'DESC' }, limit: 10 }}
```
lets break down the above render function: 

* `scope: { properties: { published: 'true', show_in_carousels: { value: ['shorts'], option: 'PARTIAL' } } }`: show published API Resources only, partial match on `shorts` on the attribute `show_in_carousels`

* `order: { created_at: 'DESC'` : order by created at descending

* `limit: 10`: only show 10


