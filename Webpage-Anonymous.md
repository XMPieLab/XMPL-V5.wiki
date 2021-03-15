# Anonymous Pages 

There are other scenarios where we will want to use XMPL HTML tags and attributes that do not involve the initial loading of a recipient. For example, we may want to start a page with login info, and only after login retrieves recipient data. We may want to create a registration form in which initially there is no recipient, but only after the user submits the data, we direct him to a personalized page (or not). There are scenarios where we will want to use XMPL outside of a viewer = recipient paradigm. All these scenarios cannot use the regular personalization schema.   

For these cases, we have the Anonymous page controller.   

```html
<body xmp-anonymous-controller xmp-cloak ></body> 
```

The top div element contains the attribute `xmp-anonymous-controller`.  

Once you set up a page to be an anonymous page, it means that it does not initially load data. You can still use all personalization tags, wherever it makes sense. For example, you can create a registration form, as we will soon, and use the same ADOR references as you did with the update form, to indicate which fields should be used to create the initial values for a recipient.    

Later in this entry, we will also review how to create a transition on the same page from an anonymous state to a personalized state, once registration is complete. 