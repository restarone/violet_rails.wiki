# Getting Available Views/Apps

To install the `mobile_client_configuration v1` plugin please enter the following script to a Violet Web Console. Replace `schema` with the target subdomain you want to install this plug-in in.

``` ruby
Apartment::Tenant.switch('schema'){ ApiNamespace.create!(name: 'mobile_client_configuration',slug: 'mobile_client_configuration',version: 1,requires_authentication: false,namespace_type: 'create-read-update-delete',properties: { tab_navigation: [ { path: "/", label: "Home" } ] }) }
```


<img width="1726" alt="Screen Shot 2023-05-08 at 5 06 29 PM" src="https://user-images.githubusercontent.com/35935196/236935163-c24bb7bf-5f3d-46ca-9335-086b8b40e761.png">


# Fork iOS repository and ship to the App Store

See iOS codebase here: https://github.com/restarone/violet_rails_ios_client