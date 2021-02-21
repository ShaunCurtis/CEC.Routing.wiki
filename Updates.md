# Update History
### 0.9, 1.0.0 and 1.0.1 version Updates

1. Added an `IntraPageNavigation` Event to the Router Session Service. [1.0.0]
1. Updated the `OnLocationChanged` Event Handler in the `RecordRouter` to recognise intra page navigation and trigger the `IntraPageNavigation` Event on the Router Session Service. [1.0.0]
1. Target Framework set to NetStandard2.1. [1.0.0]
1. Added `NavigationCancelledUrl` Property to the `RouterSessionService`.  This is populated when a Navigation Cancelled Event occurs.[1.0.1]

These changes were implemented to: 
1. Provide a specific event for handle query string navigation within the same page component - such as say from */weather/editor?id=1* to */weather/editor?id=2* or on lists implementing query string configuration of filtering/ordering/sorting.
1. Provide access to the cancelled page Url to the page/component.
1. Request to compile the library to the latest NetStandard.

### 1.1.0 Version Updates

1. Added cec.routing.js javascript interop file to interact with browser onbeforeunload event.

### 1.2.0 Version Updates

1. A renaming exercise to remove the word **PAGE**, and replace it with **ROUTE**.  Blazor Apps don't navigate between pages - and using the word pages can be very confusing for many.  They immediately associate many other classic web page attributes to Routed Components/Route Views that simply don't apply. With that comes some new method/event/property names. The old ones are marked as **OBSELETE** and will be removed in the next major 2.0 release.  The internal changes don't affect users, but those that do are in the 'IRecordRoutingComponent' interface and 'RouterSessionService':
   1. `PageUrl` becomes `RouteUrl`.
   2. `LastPageUrl` becomes `LastRouteUrl`.
   1. `IntraPageNavigation` becomes `SameComponentNavigation`,
   2. `TriggerIntraPageNavigation` becomes `TriggerSameComponentNavigation`.

1. Adding `ReturnRouteUrl` to the `RouterSessionService` so you can return from whence you came in a routed component.
2. Reworking the `OnLocationChanged` event handler to run in a more "async" fashion.  This sorts an issue with event handler blocking in WASM single thread applications.
3. Adding a `RouterDelay` property to `IRecordRoutingComponent` to give some fine control over the async behaviour of `OnLocationChanged`.

### 5.0.0 Version Updates

Code reworking to update to Net5 and incorporate Net5 Routing enhancements.  Version updating to 5 in line with the Net version!

1. Removal of all the **Obselete** marked code.[1.2.0]
2. Update of code base to the Net5.0 Router including all associated classes.
3. Reworking of the `OnLocationChanged` code into the 'RouterSessionService.CanRoute()'.
4. Changes to Router new `RunOnNavigateAsync` method to call `CanRoute()` to check if navigation allowed and handling `ReNavigateAsync`.
