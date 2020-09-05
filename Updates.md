# Update History
### 0.9, 1.0.0 and 1.0.1 version Updates

1. Added an IntraPageNavigation Event to the Router Session Service. [1.0.0]
1. Updated the OnLocationChanged Event Handler in the RecordRouter to recognise intra page navigation and trigger the IntraPageNavigation Event on the Router Session Service. [1.0.0]
1. Target Framework set to NetStandard2.1. [1.0.0]
1. Added NavigationCancelledUrl Property to the RouterSessionService.  This is populated when a Navigation Cancelled Event occurs.[1.0.1]

These changes were implemented to: 
1. Provide a specific event for handle query string navigation within the same page component - such as say from /weather/editor?id=1 to /weather/editor?id=2 or on lists implementing query string configuration of filtering/ordering/sorting.
1. Provide access to the cancelled page Url to the page/component.
1. Request to compile the library to the latest NetStandard.

### 1.1.0 Version Updates

1. Added cec.routing.js javascript interop file to interact with browser onbeforeunload event.

### 1.2.0 Version Updates

There are two sets of changes in 1.2.0.  

1. A renaming exercise to remove the word **PAGE**, and replace it with **Route**.  Blazor Apps don't navigate between pages - and using the word pages can be very confusing for many.  They immediately associate many other classic web page attributes to Routed Components/Route Views that simply don't apply. With that comes some methods/events/properties getting new names and the old ones marked as **OBSELETE**.  The internal ones don't affect users, but the ones that do are in the *IRecordRoutingComponent* interface and *RouterSessionService*:
* *PageUrl* becomes *RouteUrl*.
* *LastPageUrl* becomes *LastRouteUrl*.
* *IntraPageNavigation* becomes *SameComponentNavigation*.
* *TriggerIntraPageNavigation* becomes *TriggerSameComponentNavigation*.

1. Adding *ReturnRouteUrl* to the *RouterSessionService* so you can return from where you came in a routed component.
2. Reworking the *OnLocationChanged* event handler to run in a more "async" fashion to sort some issues with event handler blocking in WASM applications (which only have one thread).
3. Adding a *RouterDelay* property to *IRecordRoutingComponent* to give some fine control on the async behaviour of *OnLocationChanged*.


1. 



1. Added C# JSInterop method _SetPageExitCheck_ to RouterSessionService to access javascript interop code.
1. Cleaned up RouterSessionService and RecordRouter code.
1. Updated the Sample Site code to implement the _SetPageExitCheck_ in the WeatherForecast editor.
1. Added a help file to the library.