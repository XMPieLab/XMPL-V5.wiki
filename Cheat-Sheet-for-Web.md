If you need to know more about Cheat Sheet for Web in **XMPL-legacy** please follow **[the link](https://github.com/XMPieLab/XMPL-SDK/wiki/Cheat-Sheet-for-Web)**.

This page is intended for developers who are familiar with the XMPL language. This page acts as a quick reminder for the website creation workflow, and as a source for code snippets that can be easily copied and pasted.

# Download the Config File
1. In Circle, open the project that you wish to connect to.
1. Download the XMPL configuration file for the project: **Build > Library > Website > Configuration file**. The downloaded file name should be `xmpcfg.js`.
1. Copy it to the root folder of your website.

# Head
Add the following references to your HTML file, the XMPL library javascript, and the configuration file:
````html
<head>
    <!-- XMPie XMPL library -->
    <script src="./xmpcfg.js"></script>
    <script src="./xmpl.min.js"></script>
</head>
````

# Add scripts
Scripts should be included in the header. The first link includes the xmpcfg.js file that we downloaded from circle. This file includes the connection data for the project. XMPL uses it to connect to the XMPL server, and fetch the particular project data. The last link includes xmpl library. For your attention, the config value should be initialized before xmpl library.  
```html
<script src="./xmpcfg.js"></script>
<script src="./xmpl.min.js"></script>
```

# Body or div
Add the following attributes to the body or div tag of the section that needs to be personalized.
Landing pages (the page you link to with the recipient ID):
````html
<body xmp-personalized-controller
      xmp-cloak
      xmp-tracking-page-name="Landing">
YOUR PERSONAL CONTENT HERE
</body>
````
To use a custom failure page add xmp-failure-url="error.html" to the list of attributes, where error.html is your failure page.

# ADORs
#### Text 
To add text content use attribute xmp-text where value of attribute is ADORs. Formats of ADORs could be: 
* xmp.r.ador 
* xmp.r['ador'] 
* xmp['r']['ador'] 
* xmp['r'].ador 

**#### XMPieRecipientKey ADOR**

**````html**
**{{xmp.r.XMPieRecipientKey}}**
**````**

#### Graphic (Image)
Use xmp-image-asset with an img element to set it with an image which is an asset from the Circle project. The value of the xmp-image-asset attribute is an ADOR reference, whose value for a recipient will be an asset name. Use this directive outside the form element.  

For example, the following sets the image with an asset which is the value of the xmp.r.MyAdor ADOR: 
```html
<img xmp-image-asset="xmp.r.MyAdor"/> 
```

The xmp-src attribute can be used in an img element to declare a variable image URL. The attribute value may contain ADOR references to provide the image variability. For example:
```html
<img xmp-src="images/{{xmp.r['image_offer'}}" /> 
```
The HTML declaration defines an image object whose source is an image in the site images folder, the name of which is determined by the image_offer ADOR. For instance, if for the viewing recipient the value is goat.jpg, then the displayed image would be from images/goat.jpg.


#### Style 
When the ADOR value is the class name:
````html
<p xmp-class="xmp.r.FirstName" class="base">Text</p> 
````
In this case, also ensure to add all possible ADOR values as class definitions in your site's CSS.

Use of expression to determine the class name:
````html
<p xmp-class="{'gold': xmp.r['FirstName'] === 'David', 'plain': xmp.r.LastName === 'NewLastName12221' }" class="base">Text</p> 
````
In this case, also ensure to add the class options to your site CSS.

#### Visibility 
Show a tag only if the expression is true:
````html
<div xmp-show="xmp.r['IsFemale']">Text</div>
````

#### Link
Create a link to an address supplied by an ADOR.
````html
<a xmp-href="{{xmp.r['Blog']}}">users blog</a>
````

#### PDF on Demand
Create a link to a PDF on Demand touchpoint.
The PDF on Demand shows the data available at the time the link in the webpage was clicked.
````html
<a xmp-href="{{xmp.r['XMPie.PDF.P1']}}">View the PDF</a>
<a xmp-href="{{xmp.r['XMPie.PDF.P2']}}">Get your coupons</a>
````


#### Table ADOR
Coming soon

# Update
````html
<form xmp-update xmp-success-url="index.html"> 
  <ul> 
    <li>First Name: 
      <input type="text" xmp-write-ador="xmp.r['First Name']"> 
    </li> 
    <li>Last Name: 
      <input type="text" xmp-write-ador="xmp.r['Last Name']"> 
    </li> 
  </ul> 
  <input class="btn-primary" type="submit" value="save"> 
</form> 
````

Radio buttons get a slightly different form:
````html
	<input type="radio" value="Sports"  xmp-write-ador="xmp.r.MyAdor">Sports <br/>
	<input type="radio" value="Pickup"  xmp-write-ador="xmp.r.MyAdor">Pickup <br/>
	<input type="radio" value="Antique"  xmp-write-ador="xmp.r.MyAdor">Antique <br/>
````
# Self Registration (GURL)
The self registration requires an xmp-anonymous-controller:
````html
<body xmp-anonymous-controller
      xmp-cloak>
````

And the form is as follows:
````html
<form xmp-register xmp-success-url="index.html"> 
  <ul>
    <li>First Name : <input type="text" xmp-write-ador="xmp.r['First Name']"  size="30" /></li> 
    <li>Last Name : <input type="text" xmp-write-ador="xmp.r['Last Name']"  size="30" /></li> 
  </ul> 
  <input class="btn-primary" type="submit" value="save"> 
</form> 
````

# Refer a Friend
Coming soon

# Form Validation
It is common for a form to use validation. XMPL is based on vanilla javascript. 
**There are more form validation examples here: [[Form validation examples]]**

# Triggered Touchpoint
To trigger an email or external touchpoint on submitting a form, use ````xmp-success-trigger````
````html
<form xmp-update>
  Email: <input type="text" xmp-write-ador="xmp.r.Email"><br/>
  <input
    class="btn-primary"
    type="submit" 
    value="Update" 
    xmp-success-trigger="E1">
</form> 
````

To trigger a touchpoint on page load, use ````xmp-success-trigger````
````html
<body xmp-personalized-controller 
      xmp-cloak 
      xmp-tracking-page-name="Landing"
      xmp-success-trigger="E3">
````

To trigger a touchpoint on clicking a button, use ````xmp-clicked-triggered-email````
````html
<button xmp-clicked-triggered-email="E2">I Like! </button>
````

You can also trigger more than one touchpoint by separating them with a comma:
````html
xmp-success-trigger="E1,E2,X1"
````
````html
xmp-clicked-triggered-email="X3,X4"
````

**Note:** A prerequisite for external touchpoint is XMPL 3.1. In every webpage that uses an external touchpoint, make sure that the library references in the head tag refer to XMPL **3.1**. 


# User Authentication - SecURL
#### Sign-In
Coming soon

#### Sign-Out
Coming soon

#### Password Field in Registration Form

In order to mark an input as a password field in the Registration form, use the ````XMPie.Web.NewPassword```` fixed ADOR name. For example:
````html
<form xmp-register>
    <input type="password" xmp-write-ador="xmp.r['XMPie.Web.NewPassword']"> 
</form>
````

#### Password Field in Update Form

You can allow the user to change his/her password after authentication.
In order to mark an input as the new password field in the Update form, use the ````XMPie.Web.NewPassword```` fixed ADOR name.
In order to mark an input as the existing password field in the Update form, use the ````XMPie.Web.ExistingPassword```` fixed ADOR name.
For example:
````html
<form xmp-update>
        <ul>
            <li>
                Username : <input type="text" xmp-write-ador="xmp.r['UsernameAdor']">
            </li>
            <li>
                Existing Password : <input type="password" xmp-write-ador="xmp.r['XMPie.Web.ExistingPassword']">
            </li>
            <li>
                New Password : <input type="password" xmp-write-ador="xmp.r['XMPie.Web.NewPassword']">
            </li>
        </ul>
        <input type="submit" value="Update">
</form> 
````

#### Automatic Sign-In of New Registered User
Coming soon

#### Automatic Redirect to Login Page
Comming soon
 
#### Confirm Password
In the registration form, you can add a confirmed user password input, in which case the user will need to enter the password twice in order to register.
1.	Add the ````xmp-password```` attribute to the password input that is connected to the ````XMPie.Web.NewPassword```` write ADOR.
2.	Add the ````xmp-confirm-password```` attribute to the second input where the user will re-enter the password.
Example:
````html
<input type="password" xmp-password xmp-write-ador="xmp.r['XMPie.Web.NewPassword']">
<input type="password" xmp-confirm-password>
````

# Error Handling
To control the error display on your page use:
1. ````XMPLLastHttpError```` – Includes the error code and the display message. For more details about XMPL error codes, refer to XMPL Rest API help. You can access the XMPL Rest API help from Circle > Library > Web area.
2. ````xmp-turn-off-default-error```` – Prevents the default error page from being displayed when an error occurs.
````html
<body xmp-personalized-controller xmp-turn-off-default-error="true">
...
<form xmp-update xmp-success-js="onSuccess()" xmp-failure-js="onError()"></form> 
...
<script> 
  function OnError() { 
    alert("Error"); 
  } 
</script>
````

# Directive / Google Charts
Coming soon

#Google Maps
To add Google Maps, you may want to use the open-source project
[https://github.com/XMPieLab/XMPL-Maps](https://github.com/XMPieLab/XMPL-Maps)

#Wordpress
To add WordPress, you may want to use the open-source project
[https://github.com/XMPieLab/XMPL-Wordpress](https://github.com/XMPieLab/XMPL-Wordpress)
***
