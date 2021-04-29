The XMPL library can be used with React and Angular. You can see the full [React example](https://github.com/XMPieLab/XMPL-NG/tree/main/Sample%20sites/react) and [Angular example](https://github.com/XMPieLab/XMPL-NG/tree/main/Sample%20sites/angular).

# React 

React library can be used with XMPL library. To work with react application inside public/index.html add to the head xmpcfg.js and xmpl.min.js. The first should be initialized config file, the second – XMPL library.  

You can use the same syntax as for vanilla js. Only in order to use attributes in react, set up an initial value for them. If you don’t do it React gives an error and react doesn’t render this attribute to the DOM. For avoiding this problem please use: 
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
To update data from xmpl library in react you can create custom hook which every time when html renders, xmpProvider will do another render and bind new value. You need add this hook for each component that use xmpl library. 

Code example you can see [here](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/react/src/pages/utils.js).


### Success and fail handler  

To handle success or failure function after some action initialize the global function which will be called on success or failure 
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
Code example you can find [here](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/react/src/pages/ProfileInformationXMPLAndJS.js). 

### Using xmpl library with react syntax 

In order to get data from API you can use method **getAdorValues ** from API inside xmpProvider. 
Inside useEffect create API call to get ADORs value. When data is ready you can get ADORs value from the object `window.xmpProvider.store.xmp.r` 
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

When you get data from API response you can save this value to the state and use it inside react render. 
```html
<div className='form__section'> 
  <div className='form__group-title'>First Name:</div> 
  <div className='form__group'> 
    <span>{firstName}</span> 
  </div> 
</div> 
```
Code example you can find [here](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/react/src/pages/ProfileInformation.js).

# Angular 

Angular framework can be used with XMPL library. To work with XMPL inside Angular add to the index.html head xmpcfg.js and xmpl.min.js. The first should be initialized config file, the second should be initialized XMPL library. 

### Bind xmpl element to DOM 

To update data from xmpl library you can subscribe to the changes in UI. When some changes happen, we are waiting 100 milliseconds and run the render. This means it goes to html, reads all html elements in the body, checks what elements should be deleted and bind necessary elements. IsStable means that when all changes are done then we can trigger events that bind new html elements. 

```javascript
  constructor(appRef: ApplicationRef) { 
    appRef.isStable 
      .pipe(debounceTime((100))) 
      .subscribe(() => (window as any).xmpProvider.bind(document.body).render()); 
  } 
```
Code example you can find [here](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/angular/src/app/app.component.ts).

### Attribute syntax 

Since Angular has been using special syntax for their templates, for avoiding compiler error, please use inside Angular application syntax without curly brackets.  

For attributes xmp-src, xmp-href you can use syntax  `<img xmp-src="images/xmp.r['Image2']"/>` 

### Using XMPL library with Angular syntax 

In order to get data from API you can use method **getAdorValues ** from API inside xmpProvider
Inside ngOnInit create API call to get ADORs value. When data is ready you can get ADORs value from the object `window.xmpProvider.store.xmp.r`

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
 

When you get data from API response you can save the value to properties and use it inside Angular component template. 
```html
<div class="form__section"> 
  <div class="form__group-title">First Name:</div> 
  <div class="form__group"> 
    <span>{{firstName}}</span> 
  </div> 
</div>
```
Code example you can find [here](https://github.com/XMPieLab/XMPL-NG/blob/main/Sample%20sites/angular/src/app/pages/update-with-angular-syntax-personalized-page/update-with-angular-syntax-personalized-page.component.ts).
