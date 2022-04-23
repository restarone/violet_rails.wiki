# API & Data Pipeline Documentation
Violet Rails includes a flexible and powerful graph-based (JSON) object modelling framework called the API. The API consists of 5 main systems: `API Namespace`, `API Resource`, `API Action`, `API Client` and `External API Connection`

***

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

