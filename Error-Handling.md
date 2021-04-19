If you need to know more about Error Handling in **XMPL-legacy** please follow **[the link](https://github.com/XMPieLab/XMPL-SDK/wiki/Error-Handling)**.

By default, all errors are displayed to the user on a full error page. To control the error display on the page, use xmp-failure-js on the form and `xmp-turn-off-default-error="true"` to the body tag.  

```html
 <body xmp-personalized-controller xmp-turn-off-default-error="true"> 
```

**xmp-turn-off-default-error** - Prevents the default error page from being displayed when an error occurs. 

```javascript
<form xmp-update xmp-success-js="onSuccess()" xmp-failure-js="onError()"></form> 

<script> 
  function OnError() { 
    alert("Error"); 
  } 
</script>
```