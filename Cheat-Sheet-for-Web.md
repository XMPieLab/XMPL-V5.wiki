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

# Variable Text
To place the text of an ADOR use the xmp-text attribute, as in the following example: 
```html
<span xmp-text ="xmp.r['FirstName']"></span> <span xmp-text="xmp.r['LastName']"></span> 
<span xmp-text="{{xmp.r['FirstName']}} {{xmp.r['LastName']}}"></span> 
```

# Variable Images
Variable images can either come from the uProduce server, as assets, or reside on the website. Consider the following HTML snippet:  
```html
<!-- fetching an asset from the server --> 
<img xmp-image-asset="xmp.r['MainImage']"/> 
<!-- fetching an asset from the site images folder, using the ADOR to determine the value -->  
<img xmp-src="images/{{xmp.r['Image2']}}"/> 
<img xmp-src="images/xmp.r['Image2']"/> 
```
In the first img tag the attribute xmp-image-asset is used. Its value is an ADOR reference. When evaluated, the asset with the value of the ADOR MainImage for the recipient will be placed as the source of the image.  
The second example shows a variable image using local site images. The src attribute of the image is set to the image in the images folder, whose name is stored in the value of Image2 ADOR.   
Since Angular using special syntax for their templates for avoiding compiler error please use inside Angular application syntax for xmp-src as <img xmp-src="images/xmp.r['Image2']"/>  


