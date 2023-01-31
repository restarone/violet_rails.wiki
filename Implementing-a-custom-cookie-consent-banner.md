# Change management procedure

The cookie consent banner needs to be staged so that the client can review it first. If the client approves of it, it can be promoted to production. The change management procedure is outlined below.

The cookie consent buttons control accepting and rejecting cookies

``` html
<button class="cookie-consent-button" data-value="true">Accept All</button>
<button class="cookie-consent-button" data-value="false">Reject All</button>
```


## Staging

Create a snippet `cookie-consent-staging` and include the default cookie consent markup in it. You can find the default markup here: https://github.com/restarone/violet_rails/blob/master/db/migrate/20220824121504_add_cookies_consent_ui_to_subdomain.rb. Note that you have to remove all the backslashes `\` from the markup.

![cookie-consent-snippet](https://user-images.githubusercontent.com/73725297/189440249-ad7f1696-13a2-4291-a392-7ace5b9e9522.PNG)

Create a `default-staging` layout using this template: https://github.com/restarone/violet_rails/issues/1057. Include the `cookie-consent-staging` snippet in the layout. Then create a staging page, for example, `root-staging` (based on the root page) and set its layout to `default-staging`.

![default-staging](https://user-images.githubusercontent.com/73725297/189445568-c98703b8-f402-43e5-9caf-81f1549ac1ae.PNG)

Customizing the cookie consent banner:

![customizing-cookie-consent](https://user-images.githubusercontent.com/73725297/189447506-65efe174-74e9-46dd-b5e6-17a4ceda51f1.png)

You may choose to change the `href` values of `Accept All` and `Reject All` to `#` since the original values will not work in staging. Make sure to change them back when promoting to production.

### Showing the cookie consent banner properly in admin

Include all custom styles within `<style>` tags or as inline styles as part of the cookie consent banner markup to ensure that the banner shows up properly in admin. Do not include custom styles in the default layout stylesheet because it does not get applied in admin.

## Production

Go to `App Settings` and enable `Tracking`. Copy-paste the content of `cookie-consent-staging` snippet. Make sure that `Accept All` and `Reject All` buttons have the correct `href` value (in case you changed it in staging).

![cookie-consent-production-1](https://user-images.githubusercontent.com/73725297/189449154-d30eb35c-c906-4ed7-976d-4fdb1ccc25fa.PNG)
![cookie-consent-production-2](https://user-images.githubusercontent.com/73725297/189449529-4419c66e-291e-484b-bce6-f458ab2dab6f.jpg)

