With Integratingfactor.com we want to decouple end points apps from service implementation, so that end point apps can be developed independent of services. End point apps reuse existing service (actually API, because services are hidden behind the API Facade) and not require implementing a service unless absolutely needed.

This we'll accomplish with following:
* use API Facade pattern to hide any actual backend service implementations
* use well defined APIs for basic functionality needed by end point apps, e.g., for resource sync, identity, events notification/subscription etc.
* keep APIs and service implementations generic and app agnostic, to maximize reuse and minimize proliferation/redundant waste

**Q:** There still is a question of how (if needed) an app specific backend service can be implemented?  
**_A:_** It might make sense to have apps of both kind, _"end point apps"_ and _"back end apps"_, and let them both interact with services (a.k.a. APIs) as needed by the app developers.

Hence, if there is a need for app specific backend, then developers can register a **_"back end app"_** in addition to any **_"end point app"_** they may have registered for the application need. This way, any app specific context/intelligence can be pushed to a centralized back end app, and that app would be just another consumer of the APIs.

**Q:** How will back end apps be authorized for user's approval?  
**_A:_** User approval and authorization does not apply to back end apps. These apps will only communicate with the end point apps, to provide certain app specific back end functionality. Actual end point apps will be authorized and approved by the user.

As a side note, back end apps should be able to validate authorization tokens from end point apps, to get user identity and the end point client id, for implementing any user level access control etc. **_Furthermore, same authorization tokens should be forwarded by the back end apps when making platform API calls, e.g., for resource  update sync requests, because platform will need the authorization token to validate user, client ID and installation ID._**