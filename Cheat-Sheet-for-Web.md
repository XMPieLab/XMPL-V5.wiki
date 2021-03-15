# Download the Config File
1. In Circle, open the project that you wish to connect to.
1. Download the XMPL configuration file for the project: **Build > Library > Website > Configuration file**. The downloaded file name should be `xmpcfg.js`.
1. Copy it to the root folder of your website.

# Add scripts
Scripts should be included in the header. The first link includes the xmpcfg.js file that we downloaded from circle. This file includes the connection data for the project. XMPL uses it to connect to the XMPL server, and fetch the particular project data. The last link includes xmpl library. For your attention, the config value should be initialized before xmpl library.  
```html
<script src="./xmpcfg.js"></script>
<script src="./xmpl.min.js"></script>
```

# Recipient ID on Pages Redirect
Normally you would want to update a recipient input not as a first page. You will also want to redirect to another page after submitting a form.   

When providing redirect instructions, you DO NOT have to place the rid parameter in the URL as you did in the initial landing page. XMPL passes the recipient ID through local storage, so at least for the same session redirects will have the recipient ID available for them. Therefore, there is no need for update.html?rid=XXXX if it comes from index.html?rid=XXXX. 



