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

# Recipient ID on Pages Redirect
Normally you would want to update a recipient input not as a first page. You will also want to redirect to another page after submitting a form.   

When providing redirect instructions, you DO NOT have to place the rid parameter in the URL as you did in the initial landing page. XMPL passes the recipient ID through local storage, so at least for the same session redirects will have the recipient ID available for them. Therefore, there is no need for update.html?rid=XXXX if it comes from index.html?rid=XXXX. 

# Directives

### xmp-personalized-controller 
```html
<div xmp-personalized-controller xmp-cloak > 
  Welcome <span xmp-text="xmp.r['FirstName']"></span><span xmp-text="xmp.r['LastName']"></span>! 
<div> 
```
The topmost div element contains the attribute xmp-personalized-controller. It means that we create a page for personalized webpages where the personalization content is set up by the URL, which contains the recipient ID. 

### xmp-anonymous-controller
```html
<body xmp-anonymous-controller xmp-cloak ></body> 
```
Once you set up a page to be an anonymous page, it means that it does not initially load data. 

### xmp-text 
To add text content use attribute xmp-text where value of attribute is ADORs. Formats of ADORs could be: 
* xmp.r.ador 
* xmp.r['ador'] 
* xmp['r']['ador'] 
* xmp['r'].ador 

### xmp-image-asset
Use xmp-image-asset with an img element to set it with an image which is an asset from the Circle project. The value of the xmp-image-asset attribute is an ADOR reference, whose value for a recipient will be an asset name. Use this directive outside the form element.  

For example, the following sets the image with an asset which is the value of the xmp.r.MyAdor ADOR: 
```html
<img xmp-image-asset="xmp.r.MyAdor"/> 
```

### xmp-src 
The xmp-src attribute can be used in an img element to declare a variable image URL. The attribute value may contain ADOR references to provide the image variability. For example:
```html
<img xmp-src="images/{{xmp.r['image_offer'}}" /> 
```
The HTML declaration defines an image object whose source is an image in the site images folder, the name of which is determined by the image_offer ADOR. For instance, if for the viewing recipient the value is goat.jpg, then the displayed image would be from images/goat.jpg.

### xmp-href 
The xmp-href attribute can be used in an a (anchor) element to declare a variable target URL (href). The attribute value may contain ADOR references to provide the URL variability. For example: 
```html
<a xmp-href="{{xmp.r['offer_page']}}">click here</a> 
<a xmp-href="offers/{{xmp.r['offer_page']}}">click here</a> 
<a xmp-href="xmp.r['XMPie.PDF.P1']">View the PDF</a> 
```

### xmp-class 
xmp-class can be used to determine the css classes applied to an HTML element. For example:
```html
<p xmp-class="xmp.r.FirstName" class="base">Text</p> 
<p xmp-class="{'gold': xmp.r['FirstName'] === 'David', 'plain': xmp.r.LastName === 'NewLastName12221' }" class="base">Text</p> 
```
The second form determines the class name, either gold or plain, based on a condition which uses the xmp.r.Member ADOR. 

### xmp-show
xmp-show attribute can be added to any HTML element to determine whether it is visible or not. The attribute value should be an ADOR name, whose value is true or false.
```html
<div xmp-show="xmp.r['IsFemale']"></div>
```

### xmp-turn-off-default-error 
Prevents the default error page from being displayed when an error occurs. 

### xmp-cloak 
When using the XMPL controllers, anonymous or personalized, the initial login or loading of ADORs may take some time. If you want to hide areas of your page until it is done, apply to them the xmp-cloak attribute. The styles define anything with this attribute to display:none. When the page is loaded the directive definition for xmp-cloak removes itself, so the areas are not shown. 

### xmp-clicked-triggered-email
Add xmp-clicked-triggered-email to an element that when clicked, an email will be sent. The attribute should be set to the email touchpoint that will be triggered. For example: 
```html
<button xmp-clicked-triggered-email="E2">I Like! </button> 
```

## Form
There are several built-in forms that XMPL provides. The forms can be used to register a new recipient or update the data of an existing recipient. Each form contains multiple input fields that are connected to matching ADORs (write ADORs) using the xmp-write-ador attribute. When the form is submitted by clicking a submit button in the form (there is no need to define a click event or target, this is done automatically), the relevant activity is carried out (e.g. create a new recipient). As a result of the activity, you may want to redirect the viewer to another page, or run a method. 

### xmp-update
xmp-update is an XMPL attribute that you can add to a form element. When the form submit button is clicked, the recipient data is updated. Use this form to provide editing capabilities to the recipient data. xmp-write-ador attributes determine the specific ADORs that are affected by this form.

### xmp-register 
xmp-register is an XMPL attribute that you can add to a form element. When the form submit button is clicked, a new recipient is added with the form data as its initial values, per the defined xmp-write-ador attribute inputs. Use this form to register a new recipient.  

The form should be used in the context of an xmp-anonymous-controller. 

### xmp-write-ador 
Use xmp-write-ador in an XMPL form to associate an input field with an ADOR. The attribute should be placed on an HTML input or selected element and its value should be an ADOR reference. The ADOR must have a write expression (meaning it has to be a write ADOR). For example, the following binds the input field to xmp.r.Fname:
```html
<input type="text" xmp-write-ador="xmp.r.Fname" />
```

### xmp-default-value 
When using an xmp-write-ador you can, in addition, provide a xmp-default-value attribute which will be used to define an initial value to the referred write ADOR.  In case the value of retrieved ADOR is empty the default value will be assigned (update form). In case the ADOR is not exist yet, the default value will be assigned (registration form)
```html
<input type="text" xmp-write-ador="xmp.r.Fname" xmp-default-value="John" /> 
```

### [xmp-password] 
the password input which is connected to the XMPie.Web.NewPassword write ADOR.

### [xmp-confirm-password]
the confirm password input where the user will re-enter the password. 

## Success/Failure Behavior Modifiers
The attributes described in this section determine the behavior of the page in three possible scenarios:  
1. Page load  
2. Register form submit  
3. Update form submit  

In each of these cases the action may succeed or fail, and you have the ability to define how the page will behave as a result. There are several attributes to do that. For example, xmp-success-url determines a location to navigate to on successful completion of the activity.  

Particularly to forms, you may choose to define the attributes on the submit button(s) instead of on the form. Using this method, you can define different behaviors for multiple submit buttons in the same form. 

### xmp-success-trigger 

xmp-success-trigger can be added to trigger an email or external touchpoint to be sent when an activity completes successfully. The attribute value can be an Email Touchpoint ID to use for sending the email. 

### xmp-success-url 

When xmp-success-url  is added to an element and action completes successfully, the viewer will be navigated to a new website. The URL is defined by the value of the attribute. 

### xmp-failure-url 

When xmp-failure-url  is added to an element and action fails to complete, the viewer will be navigated to a new website. The URL is defined by the value of the attribute.   

### xmp-success-js 

Add xmp-success-js to run javascript code upon successful completion of the activity. The attribute value should be javascript code to run (similarly to the onclick attribute). 

### xmp-failure-js 

Add xmp-failure-js to run javascript code when the activity fails. The attribute value should be javascript code to run (similarly to the onclick attribute). 

### xmp-tracking-page-name 

xmp-tracking-page-name attribute should be placed on the top-level element, containing the controller element. This would be the element for which you defined  xmp-personalized-controller.  Its value will be the page name for purposes of tracking.


