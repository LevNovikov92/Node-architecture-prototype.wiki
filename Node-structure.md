### Overview
Every node consist of three base elements: NodeHolder, Router, Interactor. This structure allow to maintain good separation of concerns and introduce constraints between business layer and logic that will determine flow (flow logic, or routing).

### Interactor
**Interactor is a plain business logic**. It can fetch some data and make decision what kind of state will be applied. Interactor shouldn't know how to fetch data or how to apply state. It is responsible for logic only.

### Router
Router was introduced to solve deeplinking and state restoration. If we have whole tree of nodes (views or nodes without interface) we can set application in any state. We can restore previous one or come in some state defined in deeplink.

**Router responsible for state of node**. Let's say our node is prebooking screen and it have two children: PoiWidget and BookingExtra. When prebooking node was created it should show user PoiWidget. In this case Interactor have to call router (something like router.showPoiWidget()). If situation will be changed (POIs was selected) and app should show booking extra instead of PoiWidget, interactor will call router again (router.showBookingExtra()). Interactor shouldn't know HOW to apply state. Business logic knows only what kind of state should be applied in concrete situation. Router job - apply with state properly. To apply state router should build/show some children and destroy/hide some other. 

Router should know how to apply state but it should have some abstraction from DI and android framework as well.  

### NodeHolder
NodeHolder is like a bridge between Router logic and android/DI framework. NodeHolder is the one who knows how to build node and attach view.

**NodeHolder should have only two responsibilities: build and destroy node**. 
As this element will create whole node all dependency injection will happens here. In Node Architecture we will use dependency injection a bit different from usual. Basically we're attaching view and start build DI from onAttachedToWindow(). In this case View initiate flow. Current approach create view, build DI component, inject view and attach to parent after. It help to attach child router to parent router and avoid situation when parent start interaction with child before child was injected. 
NodeHolder is only one who can keep link to parent view and  node view. As NodeHolder build node it will create DI component, inject view, attach it to parent and return router to parent. Parent will attach child router to they own router.

