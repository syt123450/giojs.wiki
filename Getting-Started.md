In this chapter, we will introduce the system requirement of Gio.js, how to install the Gio in different ways, a quick start to draw your first Gio globe, and explanation of the last document together with how to use it.

- [System Requirements](#system-requirement)
- [Installation](#installation)
- [Gio.js Hello World](#giojs-hello-world)
- [Explain Last Document](#explain-last-document)

---

### System Requirement

Gio.js is solely based on Three.js and does not require other libraries. It has been tested with Three.js V1.1.1 on the following browsers.

| Browser |  Version Supported |
|:---|:---|
|Internet Explorer | 1.0+  |
|Firefox  | 1.0+  |
|  Chrome |  1.0+ |
|  Safari | 1.0+  |
|  Opera | 1.0+  |
|  iOS (Safari) | 1.0+  |
|  Android Browser | 1.0+  |



------

### Installation

you can directly download the javascript file or download from npm, yarn, or bower. You must install three.js in the meantime

- **Option 1**: <script> tag

Include the library and dependencyin the &lt;head&gt; section of your web page as shown below
```html
<script src="three.min.js"></script>
<script src="gio.min.js"></script>
```
- **Option 2**: NPM 

Install Gio.js and save the dependency to package.json
```shell
npm install gio --save
```
Import Gio.js module
```javascript
// Will Three.js be automatically installed????????
var Gio = require('gio');
```
https://www.highcharts.com/docs/getting-started/install-from-npm

- **Option 3**: Bower 
```html
<script src="gio.min.js"></script>
```
```javascript
<script>
    // Create the controller
    Gio.controller();
</script>
```
https://www.highcharts.com/docs/getting-started/install-from-bower

- **Option 4**: Yarn 
**TODO**
Now you are ready to write you first Gio.js Hello World webpage.

---

### Gio.js Hello World

With Threejs and Giojs included in your webpage, you are ready to create your first Gio Globe. We will start off by creating a globe in basic style.

1. Create a `<div>` where the globe will be rendered.
```html
<div id="globeArea" style="width: 200px; height: 200px"></div>
```        
2. Add the following code snippet to the body of you html page.

```javascript
<script>
         $(function () { 
            
                // get the container to hold the IO globe
                var container = document.getElementById( "globalArea" ); // <div> from section 1 above
            
                // create controller for the IO globe, input the container as the parameter
                var controller = new GIO.Controller( container );
            
                // use addData() API to add the the data to the controller
                controller.addData( data );
            
                // call the init() API to show the IO globe in the browser
                controller.init();
            })
</script>
```

The code above uses the JQuery way to launching code on document ready, but this can be replace by other onready handlers


3.  If everything goes well, now you should be able to see the 3D globe on your webpage like [this](link-to-jsfiddle)


---

###Explain Last Document


---