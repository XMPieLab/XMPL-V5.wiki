The XMPL library can be used with React and Angular. See a full [React example](https://github.com/XMPieLab/XMPL-NG/tree/main/Sample%20sites/react) and [Angular example](https://github.com/XMPieLab/XMPL-NG/tree/main/Sample%20sites/angular).

# React 

The React library can be used with the XMPL library. To work with the React application inside public/index.html, add to the head **xmpcfg.js** and **xmpl.min.js**. The xmpcfg.js file should be initialized first, the second - XMPL library.

You can use the same syntax as for Vanilla JavaScript. However, in order to use attributes in React, set up an initial value for them, otherwise, React gives an error and doesn’t render this attribute to the DOM. To avoid this problem use: 
```html
<div xmp-personalized-controller={""}></div> 
```

### Bind xmpl element to DOM  
```javascript
const useXmpl = () => { 
 return useEffect(() => { 
  window.xmpProvider.bind(document.body).render() 
  }) 
} 
```
To update data from the XMPL library in React, you can create a custom hook. Every time when HTML renders, xmpProvider will do another render and bind the new value. Add this hook for each component that uses the XMPL library. 

See [code example](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/react/src/pages/utils.js).


### Success and fail handler  

To handle the success or failure function, after an action initialize the global function, which will be called on success or failure. 
```html
<form 
  xmp-update={''} 
  xmp-success-js={'handleSuccess()'} 
  xmp-failure-js={'handleError()'} 
></form> 
```
```javascript
window.handleSuccess = function () { 
  alert("Success"); 
  window.location.pathname = "/success-update"; 
}; 

window.handleError = function () { 
  alert("Error"); 
  window.location.pathname = "/failure"; 
}; 
```
See [code example](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/react/src/pages/ProfileInformationXMPLAndJS.js). 

### Using xmpl library with react syntax 

In order to get data from the API you can use the **getAdorValues ** method from the API inside xmpProvider. 
Inside useEffect create an API call to get ADOR values. When data is ready you can get ADOR values from the `window.xmpProvider.store.xmp.r` object.
```javascript
const xmpReady = () => { 
  setFirstName(window.xmpProvider.store.xmp.r.FirstName); 
  setLastName(window.xmpProvider.store.xmp.r.LastName); 
}; 
 
useEffect(() => { 
  const accessToken = localStorage.getItem("serviceToken"); 
  const recipientID = localStorage.getItem("xmpRecipientID"); 
  const adorList = ["FirstName", "LastName"]; 
  window.xmpProvider.api 
   .getAdorValues(accessToken, recipientID, true, adorList, [], false) 
   .then(xmpReady); 
}, []); 
```

When you get data from the API response, you can save this value to the state and use it inside react render. 
```html
<div className='form__section'> 
  <div className='form__group-title'>First Name:</div> 
  <div className='form__group'> 
    <span>{firstName}</span> 
  </div> 
</div> 
```
See [code example](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/react/src/pages/ProfileInformation.js).

# Angular 

The Angular library can be used with the XMPL library. To work with the React application inside public/index.html, add to the head xmpcfg.js and xmpl.min.js. The xmpcfg.js file should be initialized first, the second - XMPL library.

### Bind XMPL element to DOM 

To update data from the XMPL library you can listen to the changes in the UI. appRef is a reference to an Angular application running on a page. This class has the isStable property that returns an Observable. It indicates when the application is stable or unstable. 
When some changes take place, we wait 100 milliseconds and then run the render. This means that the xmpProvider method bind goes to HTML, reads all HTML elements in the body, checks what elements should be deleted, and binds the necessary elements. IsStable means that when all changes are done we can trigger events that bind the new HTML elements. 

```javascript
  constructor(appRef: ApplicationRef) { 
    appRef.isStable 
      .pipe(debounceTime((100))) 
      .subscribe(() => (window as any).xmpProvider.bind(document.body).render()); 
  } 
```
See [code example](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/angular/src/app/app.component.ts).

### Attribute syntax 

Since Angular uses special syntax for their templates to avoid compiler errors, use inside the Angular application syntax without curly brackets.  

For the xmp-src, xmp-href attributes you can use the `<img xmp-src="images/xmp.r['Image2']"/>` attributes.

### Using the XMPL library with Angular syntax 

In order to get data from the API, you can use the **getAdorValues ** method from the API inside xmpProvider.
Inside ngOnInit create an API call to get ADOR values. When data is ready you can get ADOR values from the `window.xmpProvider.store.xmp.r` object.

```javascript
ngOnInit(): void { 
  this.getRecipientAdors(); 
} 

getRecipientAdors() { 
  const accessToken = localStorage.getItem('serviceToken'); 
  const adorList = ['FirstName', 'LastName']; 
  (window as any).xmpProvider.api.getAdorValues(accessToken, this.rid, true, adorList, [], false) 
      .then(this.xmpReady) 
} 

get firstName() { 
  return this._firstName; 
} 

get lastName() { 
  return this._lastName; 
} 

xmpReady = () => { 
  this._lastName = (window as any).xmpProvider.store.xmp.r.LastName; 
  this._firstName = (window as any).xmpProvider.store.xmp.r.FirstName; 
} 
```
 

When you get data from the API response, you can save the value to properties and use it inside the Angular component template. 
```html
<div class="form__section"> 
  <div class="form__group-title">First Name:</div> 
  <div class="form__group"> 
    <span>{{firstName}}</span> 
  </div> 
</div>
```
See [code example](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/angular/src/app/pages/update-with-angular-syntax-personalized-page/update-with-angular-syntax-personalized-page.component.ts).
