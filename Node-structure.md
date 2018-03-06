## Node structure ##
![node structure](https://raw.githubusercontent.com/LevNovikov92/Node-architecture-prototype/grab-proto/system-base/readme-structure/Node%20architecture%20-%20node%20structure.png)

### Overview
Every `Node` consists of three base elements: `NodeHolder`, `Router`, `Interactor`. This structure allows to maintain the good separation of concerns and introduce `constraints` between business layer and logic that will determine `flow` (flow logic, or routing).

### Interactor
**Interactor is a plain business logic and state machine**. It can fetch some data and make the decision what kind of state will be applied. Interactor doesn't know how to `fetch data` or how to `apply state`, all these responsibilities `are delegated`. It is responsible for `logic only`.

### Router
The router was introduced to solve deep linking, state restoration, and back stack. If we have the whole tree of nodes (views or nodes without interface) we can set application in any state. We can restore previous one or come in some state defined in deep links.

**Router responsible for the state of node**. Let's say our node is prebooking screen and it has two children: PoiWidget and BookingExtra. When the prebooking node was created it should show user PoiWidget. In this case, Interactor has to call router (something like router.showPoiWidget()). If the situation will be changed (POIs was selected) and the app should show booking extra instead of PoiWidget, interactor will call router again (router.showBookingExtra()). Interactor shouldn't know HOW to apply state. Business logic knows only what kind of state should be applied in the concrete situation. Router job - apply with state properly. To apply state router should build/show some children and destroy/hide some other. 

`The router should know how to apply state` but it should have some abstraction from DI and android framework as well.  

### NodeHolder
NodeHolder is like a `bridge between Router logic and Android/DI` frameworks. NodeHolder is the one who knows how to build node and attach view.

**NodeHolder should have only two responsibilities: build and destroy node**. 
As this element will create the whole node, all dependency injection will happen here. In Node Architecture we will use dependency injection a bit different from usual. Usually, we're attaching view and start to build DI after `onAttachedToWindow()` get called. In this case View initiate flow. 

Current approach: 
* creates view
* build DI component
* inject view with dependencies 
* attach the view to the parent

It helps to attach child router to parent router and avoid the situation when parent start interaction with the child before the child was injected. 
NodeHolder is only one who can keep link to parent view and  node view. As NodeHolder build node it will create DI component, inject view, attach it to parent and return router to parent. Parent will attach child router to they own router.

