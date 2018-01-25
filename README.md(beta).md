    .
    ├── Title + Logo
    |
    ├── Tags  
    |    ├── chat (??)
    |    ├── npm (version#)      
    |    ├── license (MIT)
    |    ├── downloads (#)
    |    ├── build (xx%)
    |    └── coverage (xx%)
    |
    ├── Screenshot (??)
    |  
    ├── Getting started
    |    ├── Installation (for browser, npm, bower)
    |    ├── Usage (One example with HTML code)
    |    └── Example (Link to live examples in jsfiddle)
    |    
    └── Documentation
         ├── API(link to docs folder in the github repo)
         ├── Website (link to website)
         └── other documents

# Gio.js
<!-- [START badges] -->
[![Latest NPM release][npm-badge]][npm-badge-url]
[![License][license-badge]][license-badge-url]
[![Dependencies][dependencies-badge]][dependencies-badge-url]
[![Dev Dependencies][devDependencies-badge]][devDependencies-badge-url]
<!-- [END badges] -->

<!-- [START screenshot] -->
Screenshot goes here:

![screenshot-url]
<!-- [END screenshot] -->

<!-- [START getstarted] -->
## Getting Started

### Installation
Direct <script> include:
```html
<script src="js/Gio.min.js"></script>
```
or 
```html
<script src="https://gio-js-cdn-link"></script>
```
NPM:
```bash
# name of the package yet to be finalized
npm install gio.js
```

### Usage
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello World (Simplest Usage) / Gio.js</title>

    <!-- JQuery is not necessary, it is used for AJAX in this demo -->

    <script src="js/jquery.min.js"></script>

    <!-- must include Three.js library before Gio.js-->

    <script src="js/three.min.js"></script>

    <!-- must include the Gio.js library-->

    <script src="../build/Gio.js"></script>

    <link rel="stylesheet" href="css/common.css">

    <style>

        #globalArea {

            height: 100%;
            width: 100%;
            margin: 0;
            padding: 0;

        }

    </style>

</head>
<body>

<header>A demo showing the simplest usage of Gio.js</header>

<div id="globalArea"></div>

<div class="view_source">
    <a href="https://github.com/syt123450/Gio.js/blob/master/examples/00_hello_world(simplest).html">View Source</a>
</div>

<script>

    // get the container to hold the IO globe

    var container = document.getElementById( "globalArea" );

    // create controller for the IO globe, input the container as the parameter

    var controller = new GIO.Controller( container );

    // ask a file for the JSON data, using AJAX to load the data

    $.ajax( {

        url: "data/countryData.json",
        type: "GET",
        contentType: "application/json; charset=utf-8",
        async: true,
        dataType: "json",
        success: function ( inputData ) {

            // if received the data, use addData() API to add the the data to the controller

            controller.addData( inputData );

            // call the init() API to show the IO globe in the browser

            controller.init();

        }

    } );

</script>

</body>
</html>
```

### Live Examples
Go to this [link](link)

<!-- [END getstarted] -->

<!-- [START documentation] -->
## Documentation
Explore the [API documentation](![api-url]) and the [website](![website-url]) to learn more 
### API

### Website

<!-- [END documentation] -->


[screenshot-url]: http://via.placeholder.com/400x300
[npm-badge]: https://img.shields.io/npm/v/three.svg
[npm-badge-url]: https://www.npmjs.com/package/three
[license-badge]: https://img.shields.io/npm/l/three.svg
[license-badge-url]: ./LICENSE
[dependencies-badge]: https://img.shields.io/david/mrdoob/three.js.svg
[dependencies-badge-url]: https://david-dm.org/mrdoob/three.js
[devDependencies-badge]: https://img.shields.io/david/dev/mrdoob/three.js.svg
[devDependencies-badge-url]: https://david-dm.org/mrdoob/three.js#info=devDependencies
[website-url]: https://github.com/syt123450/Gio.js/blob/master/website/index.html
[api-url]: https://github.com/syt123450/Gio.js/blob/master/website/index.html


