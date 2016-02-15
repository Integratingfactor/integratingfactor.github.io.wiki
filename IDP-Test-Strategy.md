There are following categories to test:
* Interactive: involves user interaction
  * oAuth user token authorization
  * oAuth user token grant implicit
  * oAuth user authentication
* User API: involves `ENDPOINT`/`BACKEND` app interaction with IDP (_needs  `auth_code`/`access_token` from user interaction_)
  * oAuth user token grant auth_code
  * oAuth user token grant refresh
  * oAuth user token validation
  * User tenant registration management
  * User tenant user role management
  * User tenant user provisioning
  * User app registration management
* Service API: involves `SERVICE` app interaction with IDP using resource owner token (_no dependence on any parameter from user interaction_)
  * oAuth service token grant implicit
  * oAuth service token grant refresh
  * oAuth service token validation
  * Service tenant user role management
  * Service tenant user provisioning
  * Service app registration management
