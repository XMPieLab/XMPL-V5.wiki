This page contains an example of code samples that demonstrate form field validation techniques. 
You can use simple Client-side form validation. More about it you can read following [the link](https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation)

**Note:** You are currently viewing the XMPL-NG wiki. If you wish to visit the XMPL-Legacy wiki, click [here](https://github.com/XMPieLab/XMPL-SDK/wiki/Form-validation-examples).

# Input type='text'
#### Required (mandatory)
Simply add the "required" parameter to the input tag to make a text input field mandatory:
````html
<input class="input__element" type="text" size="30" xmp-write-ador="xmp.r['FirstName']" required />
````

````css
.input__element:required:invalid {
  border: 1px solid red;
}

.input__element:required:valid {
  border: 1px solid green;
}
````

You can test and adjust the above sample code in a personalized or anonymous page:
[<img src="/XMPieLab/XMPL-SDK/blob/master/Images/sampleAnonymous.png" alt="Anonymous Sample">](http://codepen.io/scouch1/pen/pbGrmw)
[<img src="/XMPieLab/XMPL-SDK/blob/master/Images/samplePersonalized.png" alt="Personalized Sample">](http://codepen.io/scouch1/pen/ZOPywb?rid=Fred)

You can check code example following [the link](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/jquery/pages/registration.html)