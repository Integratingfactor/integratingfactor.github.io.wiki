Lets draw out an architecture for PoS Service application to develop some clarity in Integratingfactor.com platform requirements.

We'll have following components in the system...

#### PoS Application Components
These are the components owned and implemented by developers of PoS application. They consist of a backend service (if required), and an end point client app. Developers will register these apps with the IDP service, along with any necessary tenant/org restrictions for users of this application.
* **PoS Backend App** : provides following backend functionality
  * _interface to process PoS catalogues_
  * _push update sync for end points to download catalogue updates_
  * _provide API for SKU lookup with details_
* **PoS Endpoint App** : provides end point app to provide following functionality
  * _local catalogue for search by name_
  * _blob store resource for syncing shopping cart_
  * _backend lookup for SKU details for shopping cart_
  * **_provides localized pricing/tax/CRV based on user profile and address (zip)_**

#### iF Common Application Services
These are common application services provided by Integratingfactor.com for developers, so that they don't have to implement backend apps for common functionality. Goal here is to maximize reuse, and minimize proliferation of redundant services.
* **Blobstore Backend App** : this is the common backend service provided by Integratingfactor.com for basic shared storage functionality
  * _maintains blob stores by user and client id_
  * _registers blob store resource with platform resource sync service_

#### iF Platform Services
These are the core Integratingfactor.com platform services, layered by the API Facade pattern. These platform services provide core functionality, e.g., identity provider, resource sync notifications etc.
* **IDP Service** : this is the identity provider service
  * _provides developer portal for app registration and onboarding_
  * _provides user portal for user self registration_
  * _provides tenant admin portal for org/tenant management and user onboarding_
* **Resource Sync Service** : this is the resource sync service
  * _provides interface to register resources by backend applications_
  * _provides interface to create resource update sync requests by backend applications_
