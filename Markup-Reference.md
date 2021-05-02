The following provides a full reference to all markup that you can add to your webpage when including XMPL.

**Note:** You are currently viewing the XMPL-NG wiki. If you wish to visit the XMPL-Legacy wiki, click [here](https://github.com/XMPieLab/XMPL-SDK/wiki/Markup-Reference).

# Setup

Setup related attributes. For more information on setting up an XMPL page, refer to [[Your First Personalized Page]].

### ng-app

Not supported

### ng-controller
Not supported

### xmp-personalized-controller
The topmost div element contains the `xmp-personalized-controller` attribute. This means that we create a page for personalized webpages where the personalization content is set up by the URL, which contains the recipient ID. 
````html
<div xmp-personalized-controller xmp-cloak > 
  Welcome <span xmp-text="xmp.r['FirstName']"></span><span xmp-text="xmp.r['LastName']"></span>! 
<div> 
````

### xmp-anonymous-controller 
Once you set up a page to be an anonymous page, it does not initially load data. 


````html
<body xmp-anonymous-controller xmp-cloak ></body> 
````


# Basics

### xmp-text 
To add text content use the `xmp-text` attribute, where the value of the attribute is an ADOR. Available ADOR Formats are: 

* xmp.r.ador 
* xmp.r['ador'] 
* xmp['r']['ador'] 
* xmp['r'].ador

````html
Welcome <span xmp-text="xmp.r['FirstName']"></span><span xmp-text="xmp.r['LastName']"></span>! 
````

### xmp-src
The `xmp-src` attribute can be used in an img element to declare a variable image URL. The attribute value may contain ADOR references to provide the image variability. For example:  
 
````html
<img xmp-src="images/{{xmp.r['image_offer'}}" /> 
````

The HTML declaration defines an image object whose source is an image in the site images folder, the name of which is determined by the image_offer ADOR. For instance, if for the viewing recipient the value is goat.jpg, then the displayed image would be from images/goat.jpg. 

The HTML declaration defines an image object whose source is an image in the site images folder, the name of which is determined by the `image_offer` ADOR. For instance, if for the viewing recipient the value is `goat.jpg`, then the displayed image would be from `images/goat.jpg`.


### xmp-href
The xmp-href attribute can be used in an a (anchor) element to declare a variable target URL (href). The attribute value may contain ADOR references to provide the URL variability. For example: 

````html
<a xmp-href="{{xmp.r['offer_page']}}">click here</a> 
<a xmp-href="offers/{{xmp.r['offer_page']}}">click here</a>
<a xmp-href="xmp.r['XMPie.PDF.P1']">View the PDF</a>
````

This example shows three methods of using `xmp-href`. In the first, the ADOR contains the full URL to the target page, and in the second, the ADOR contains part of the URL to the target page. In the third, the ADOR is the automatic ADOR for a PDF on Demand touchpoint and the ADOR contains the full URL to the target page.

### xmp-class

xmp-class can be used to determine the css classes applied to an HTML element. For example: 

````html
<p xmp-class="xmp.r.FirstName" class="base">Text</p> 
<p xmp-class="{'gold': xmp.r['FirstName'] === 'David', 'plain': xmp.r.LastName === 'IncorrectName' }" class="base">Text</p> 
````

The second form determines the class name, either gold or plain, based on a condition that uses the xmp.r.Member ADOR. 

### xmp-show

xmp-show attribute can be added to any HTML element to determine whether it is visible or not. The attribute value should be an ADOR name, whose value is true or false. 

````html
<div xmp-show="xmp.r['IsFemale']"></div>
````

### xmp-repeat
Coming soon

# Assets

Assets are content elements, such as images and text files, that are uploaded to the Circle campaign. You can use these assets in your HTML by adding assets-specific attributes, such as `xmp-image-asset`, and providing as their values ADORs that when personalized, will have the name of those assets.

### xmp-image-asset
Use xmp-image-asset with an img element to set it with an image that is an asset from the Circle project. The value of the xmp-image-asset attribute is an ADOR reference, whose value for a recipient will be an asset name. Use this directive outside the form element.  

For example, the following sets the image with an asset which is the value of the xmp.r.MyAdor ADOR: 

````html
<img xmp-image-asset="xmp.r.MyAdor"/> 
````

### xmp-text-asset
Coming soon

### xmp-html-asset
Coming soon

# Forms
There are several built-in forms that XMPL provides. The forms can be used to register a new recipient or update the data of an existing recipient. Each form contains multiple input fields that are connected to matching ADORs (write ADORs) using the xmp-write-ador attribute. When the form is submitted by clicking a submit button in the form (there is no need to define a click event or target, this is done automatically), the relevant activity is carried out (e.g. create a new recipient). As a result of the activity, you may want to redirect the viewer to another page or run a method. 

### xmp-write-ador
Use xmp-write-ador in an XMPL form to associate an input field with an ADOR. The attribute should be placed on an HTML input or selected element and its value should be an ADOR reference. The ADOR must have a written expression (meaning it has to be a write ADOR). For example, the following binds the input field to xmp.r.Fname:   

````html
<input type="text" xmp-write-ador="xmp.r.Fname" />
````

### xmp-default-value
When using an xmp-write-ador you can, in addition, provide a xmp-default-value attribute which will be used to define an initial value to the referred write ADOR.  In case the value of retrieved ADOR is empty the default value will be assigned (update form). In case the ADOR is not existed yet, the default value will be assigned (the registration form) 

````html
<input type="text" xmp-write-ador="xmp.r.Fname" xmp-default-value="John" /> 
````

### xmp-update
xmp-update is an XMPL attribute that you can add to a form element. When the form submit button is clicked, the recipient data is updated. Use this form to provide editing capabilities to the recipient data. xmp-write-ador attributes determine the specific ADORs that are affected by this form. 

### xmp-register
xmp-register is an XMPL attribute that you can add to a form element. When the form submit button is clicked, a new recipient is added with the form data as its initial values, per the defined xmp-write-ador attribute inputs. Use this form to register a new recipient.  

The form should be used in the context of an xmp-anonymous-controller. 

### xmp-refer
Coming soon

### [xmp-password] 
The password input which is connected to the XMPie.Web.NewPassword write ADOR. 

### [xmp-confirm-password]
The confirm password input where the user will re-enter the password. 

# Success/Failure Behavior Modifiers
The attributes described in this section determine the behavior of the page in three possible scenarios:  

1.Page load  
2.Register form submit  
3.Update form submit  

In each of these cases, the action may succeed or fail, and you have the ability to define how the page will behave as a result. There are several attributes to do that. For example, xmp-success-url determines a location to navigate to on successful completion of the activity.  

Particularly to forms, you may choose to define the attributes on the submit button(s) instead of on the form. Using this method, you can define different behaviors for multiple submit buttons in the same form.

### xmp-success-trigger
xmp-success-trigger can be added to trigger an email or external touchpoint to be sent when an activity completes successfully. The attribute value can be an Email Touchpoint ID to use for sending the email. 

### xmp-success-url
When xmp-success-url is added to an element and the action completes successfully, the viewer will be navigated to a new website. The URL is defined by the value of the attribute. 

### xmp-failure-url
When xmp-failure-url is added to an element and action fails to complete, the viewer will be navigated to a new website. The URL is defined by the value of the attribute.   

### xmp-success-js
Add xmp-success-js to run javascript code upon successful completion of the activity. The attribute value should be javascript code to run (similarly to the onclick attribute). 

### xmp-success-ng
Not supported

### xmp-failure-js
Add xmp-failure-js to run javascript code when the activity fails. The attribute value should be javascript code to run (similarly to the onclick attribute). 

### xmp-failure-ng
Not supported

# Tracking

### xmp-tracking-page-name
xmp-tracking-page-name attribute should be placed on the top-level element, containing the controller element. This would be the element for which you defined xmp-personalized-controller. Its value will be the page name for purposes of tracking.   

### xmp-tracking-action
Coming soon

# Social Media Share

### xmp-facebook-share
Coming soon

### xmp-twitter-share
Coming soon

# Email

Email sending may be triggered by placing the `xmp-clicked-triggered-email` attribute on areas where a click triggers the sending of an email, as well as defining `xmp-success-trigger` on the form/page controller. The attributes below control email sending.

### xmp-email
Coming soon

### xmp-clicked-triggered-email

`xmp-clicked-triggered-email` attribute can be placed on a clickable element to trigger email sending when that element is clicked.  The value of this attribute should be either an email touchpoint ID.

### xmp-unsubscribe
Coming soon

# Forced Async Loading

When a personalized page is loaded the ADOR references for it are scanned and later the page requests the values of these ADORs for the viewing recipient. Some ADORs, such as uImage-based image ADORs, take a long time to compute, and are therefore loaded asynchronously, automatically displaying a *loading* indicator until the image is loaded.

In some cases you may want to control the ADOR loading so that even if the images are not uImage ADORs they are loaded asynchronously, as they take a long time to compute. The `xmp-async` and `xmp-load-async-ador` help you control whether certain ADORs are be fetched asynchronously. 

### xmp-async
Coming soon

### xmp-load-async-ador
Coming soon

# Page Load Behavior Tweaks

### xmp-cloak
When using the XMPL controllers, anonymous or personalized, the initial login or loading of ADORs may take some time. If you want to hide areas of your page until it is done, apply to them the xmp-cloak attribute. The styles define anything with this attribute to display:none. When the page is loaded the directive definition for xmp-cloak removes itself, so the areas are not shown. 

### xmp-update-on-page-load
Coming soon

### xmp-load-ador
Coming soon

### xmp-load-ador-timeout
Coming soon

### xmp-no-caching
Coming soon

### xmp-turn-off-default-error 
Prevents the default error page from being displayed when an error occurs. 