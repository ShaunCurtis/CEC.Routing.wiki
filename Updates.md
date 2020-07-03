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
1. Added C# JSInterop method _SetPageExitCheck_ to RouterSessionService to access javascript interop code.
1. Cleaned up RouterSessionService and RecordRouter code.
1. Updated the Sample Site code to implement the _SetPageExitCheck_ in the WeatherForecast editor.
1. Added a help file to the library.