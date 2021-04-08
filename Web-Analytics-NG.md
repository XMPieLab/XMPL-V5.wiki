To set up tracking for an XMPL page you must start with defining an `xmp-tracking-page-name` for the top-level XMPL element. This would be the element for which you defined `xmp-personalized-controller`. 

The value of `xmp-tracking-page-name` should be a meaningful name. You can use the webpage file name, or any logical name that would indicate its functionality in a report.    

For example, in ["update.html"](https://github.com/XMPieLab/XMPL-NG-SDK/blob/main/Sample%20sites/jquery/pages/update-profile-xmpl-syntax.html) the name "Update Profile XMPL jquery" is used:
 
```html
<div xmp-personalized-controller xmp-tracking-page-name="Update Profile XMPL jquery" xmp-cloak></div> 
```

The tracking page name will be used as the page name parameter for all tracking activity that occurs on the page.  

In addition, defining a name automatically triggers tracking of page entry and page exit events, using "Page Load" and "Page Leave" as default action names. Action names provide a method for deciphering one activity from another.   

**Note:** Only personalized pages are tracked. Google Analytics or other tools can be used to track anonymous pages. 