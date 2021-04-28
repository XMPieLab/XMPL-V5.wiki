This entry discusses several elements of a personalized site that are required for its setup:
* the XMPL library
* the xmpcfg.js configuration file
* the xmpProvider

**Note:** You are currently viewing the XMPL-NG wiki. If you wish to visit the XMPL-Legacy wiki, click [here](https://github.com/XMPieLab/XMPL-SDK/wiki/XMPL-Library-Infrastructure).


# XMPL Library

**xmp.min.js** - a Javascript file defining the custom HTML tags and attributes used by the library.

# The xmpcfg.js File

The file downloaded from a Circle project contains a JavaScript definition of the connection data to the Circle project (and through it to the uProduce campaign supporting it). A typical xmpcfg.js file looks like this:

````javascript
var xmpcfg = {
	access: { 
		accessToken: 'A KEY', 
		url: 'A URL'
	}
};
````

(Other keys may be defined under `access`, but are irrelevant to the functionality of the library).

The file defines an xmpcfg object with a single 'access' key. In it are two keys: 
* `accessToken` - An identifier of the Circle project for the XMPL server to use in order to identify this project/campaign, out of the available projects/campaigns.
* `url` - The URL of the XMPL server to use for this webpage.

# xmpProvider
XMPL provides simple access to the XMPL methods. To get access to these methods use the global `xmpProvider` variable.  

`XmpProvider` is an entry point to the library. It includes the render method which we use to update HTML elements. XmpProvider has getters such as api, store, trackEvent, and bind.

## API
A service that provides access to the API call methods. In order to use the API call, use the following methods: 

### addRecipient(adors) 

- adors - array of requested ADORs. 

### getAdorValues(accessToken, rid, isLogin, adors, resolved, async) 

    * accessToken - string - accessToken from config;
    * rid - string - the recipient ID of the recipient for whom to get the ADORs;
    * isLogin - boolean - set the value to "true" to eliminate the need to make two calls – one login and one ADOR fetching;
    * adors - array - array of requested ADORs;
    * resolved[optional] - array - array of ador names. ADORs in this list should go through asset resolving. Note that it may be that 'resolved' will appear but 'adors' will not;
    * async[optional] - boolean - if not passed, a result is returned that when complete will have the recipient data key/value object. if true, an async request will start a query job on the server, and return with a job ID.  

### updateAdors(adors) 

- adors - an array of requested ADORs. 

### trigger(touchPointID, customizations) 

- touchPointID - touchpoint friendly id 

### events(accessToken, options) 

* accessToken - accessToken from config file;
* options - options object contain extra data about the event and access data.  
    * sync - defaults to false. If true the method call becomes synchronous and will return only when the HTTP request is complete. This is generally a bad idea unless you are tracking a page leave event, in which case if you don't use it the event recording may not happen. 
    * type - can be Page Visit, Clicked, Page Leave 
    * recipientID - recipient to track this event for. At this point in time tracking is only enabled for cases where the page is personalized, and so recipientID is actually mandatory., 
    * PageName - can be any string (Link name, Button name), 
    * ActionName - can be any string (Link name, Button name), 
    * date - current date string 

    Also, optional parameters that are generated on the client:
    * ScreenResolution - client window resolution,
    * Browser - browser name and version,
    * Platform - os name and version,
    * HumanLanguage - browser language,
    * ReferringPageURI - page URL for the page that lead to this page, if relevan,
    * PageParamы - page query string parameters,
    * JavaEnabled  - javascript enabled on page. for this solution it'll alwasy be true, value: 'true',
    * ISLandingPage - indication for landing page, will be added by uCreate XM Server, value: 'TBD',
    * ClientIP - will be added by server, value: 'TBD',
    * UserSession - server session ID, will be added by server, value: 'TBD' 

## Bind  

Service which takes document.body, goes to html, reads all html elements in the body, checks what elements should be deleted and bind necessary elements. And do another render. 

## Store 

Service which can return recipient id and adors. To get rid use  window.xmpProvider.store.xmp.recipientID variable. To get ador (e.g., FirstName) use window.xmpProvider.store.xmp.r.FirstName. 

## TrackEvent 

Service which creates tracking events. Service includes methods: 
* trackingVisit - send an event when a user visits the page
* trackingLeave - send an event when user leave the page 
* browserParams – list parameters that can send information about the current browser 

### TrackingLeave 

TrackEvent service provides access to the method trackingLeave. This method will be called when we have on the page attribute xmp-tracking-page-name and when will be called beforeunload event. In order to trigger an event on page leave in react or angular routing, you can use this method manually in component unmount.  
`window.xmpProvider.trackEvent.trackingLeave()`

