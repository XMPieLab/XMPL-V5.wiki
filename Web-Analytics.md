This is **XMPL-NG**. If you want **XMPL-legacy** please move please follow [the link](https://github.com/XMPieLab/XMPL-SDK/wiki/Web-Analytics).

We have an exciting campaign, with flashing graphics and astounding interactivity, and of course, it is personalized.    

We now need to analyze it. For example, we want to learn how many people reached the important pages and what did they do on them; does user behavior differ according to age group; do certain users want to receive a specific type of offering, while others a different one. 

We can perform such analysis using XMPie's Marketing Console application, and the ability of XMPL-based sites to gather information.

Performing analysis with XMPie's Marketing Console is very useful because you can use all the information from the user database. This means presenting it in reports as well as making queries based on it. This is a result of having the recipient data available *in addition* to the website behavior data.

In this entry, we will discuss how to gather website behavior data in order to generate interesting reports.

The options for tracking are as follows:

1. Track page entry and exit.
2. Track success and failure to submit update, registration, and referral forms.(coming soon)
3. Track interaction with various page elements.(coming soon)

An example page that utilized most of the tracking options is ["update.html"](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/jquery/pages/update-profile-xmpl-syntax.html).

**Note:** You are currently viewing the XMPL-NG wiki. If you wish to visit the XMPL-Legacy wiki, click [here](hhttps://github.com/XMPieLab/XMPL-SDK/wiki/Web-Analytics).

# The Basics

To set up tracking for an XMPL page you must start with defining an `xmp-tracking-page-name` for the top-level XMPL element. This would be the element for which you defined `xmp-personalized-controller`. 

The value of `xmp-tracking-page-name` should be a meaningful name. You can use the webpage file name, or any logical name that would indicate its functionality in a report.    

For example, in ["update.html"](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/jquery/pages/update-profile-xmpl-syntax.html) the name "Update Profile XMPL jquery" is used:
 
```html
<div xmp-personalized-controller xmp-tracking-page-name="Update Profile XMPL jquery" xmp-cloak></div> 
```

The tracking page name will be used as the page name parameter for all tracking activity that occurs on the page.  

In addition, defining a name automatically triggers tracking of page entry and page exit events, using "Page Load" and "Page Leave" as default action names. Action names provide a method for deciphering one activity from another.   

**Note:** Only personalized pages are tracked. Google Analytics or other tools can be used to track anonymous pages. 

# Track Action Success and Failure
Coming soon

# Tracking General Activity on the Page
Coming soon
