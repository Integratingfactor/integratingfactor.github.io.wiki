With Integratingfactor.com we want to decouple end points apps from service implementation, so that end point apps can be developed independent of services. End point apps reuse existing service (actually API, because services are hidden behind the API Facade) and not require implementing a service unless absolutely needed.

This we'll accomplish with following:
* use API Facade pattern to hide any actual backend service implementations
* use well defined APIs for basic functionality needed by end point apps, e.g., for resource sync, identity, events notification/subscription etc.
* keep APIs and service implementations generic and app agnostic, to maximize reuse and minimize proliferation/redundant waste