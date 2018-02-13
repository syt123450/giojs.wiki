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

- introduction: ()
- update badge: 
- update getting started
- documentation
1. website (one line or two line introduction): vue.js
2. github document: getting start.md, basic concepts.md, api.md, developer guide.md
3. source code: example, src, test
- for developer: intro + link to developer guide
- contributor: thanks + link to github contributor page (link)


# Gio.js
**Gio.js** is an open source library for data visualization library based on a 3D globe. This library is inspired by [original project](). What makes Gio.js different is that it is fully customizable and developer friendly.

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

To use a Gio in your own web page, include the "gio.min.js" and "three.min.js" in your html, and prepare a div to "draw" IO globe:

```html

<!DOCTYPE HTML>
<html>
<head>

  <!-- must include three.min.js library-->
  <script src="three.min.js"></script>

  <!-- must include Gio.min.js library-->
  <script src="Gio.min.js"></script>

</head>
<body>

  <!-- container to draw IO globe-->
  <div id="globalArea"></div>

</body>
</html>

```
A 3D IO globe can be created through:

```html

<script>

    // get the container to hold the IO globe
    var container = document.getElementById( "globalArea" );

    // create controller for the IO globe, input the container as the parameter
    var controller = new GIO.Controller( container );

    // use addData() API to add the the data to the controller
    controller.addData( data );

    // call the init() API to show the IO globe in the browser
    controller.init();

</script>
```
See [this](jsfiddle-link) in jsffiddle.

### Live Examples
Explore [live examples](link) on jsfiddle.

<!-- [END getstarted] -->

<!-- [START documentation] -->
## Documentation
Go to the [API documentation](https://github.com/syt123450/Gio.js/blob/master/website/index.html) or visit the [website](https://github.com/syt123450/Gio.js/blob/master/website/index.html) to learn more.
<!-- [END documentation] -->


[screenshot-url]: http://via.placeholder.com/400x300
[npm-badge]: https://img.shields.io/npm/v/three.svg
[npm-badge-url]: https://www.npmjs.com/package/giojs
[license-badge]: https://img.shields.io/npm/l/three.svg
[license-badge-url]: ./LICENSE
[dependencies-badge]: https://img.shields.io/david/mrdoob/three.js.svg
[dependencies-badge-url]: https://david-dm.org/mrdoob/three.js
[devDependencies-badge]: https://img.shields.io/david/dev/mrdoob/three.js.svg
[devDependencies-badge-url]: https://david-dm.org/mrdoob/three.js#info=devDependencies


