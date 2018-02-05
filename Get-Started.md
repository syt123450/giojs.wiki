# GIO document:

---

[TOC]

---

##Getting Start

In this chapter, we will introduce the system requirement of the Gio, how to install the Gio in different ways, a quick start to draw your first Gio globe, and explanation of the last document together with how to use it.

You can go to the section of this chapter from the content below:

- [System Requirement](#system-requirement)
- [Install](#install)
- [Your First Gio Globe](#your-first-gio-globe)
- [Explain Last Document](#explain-last-document)

---

### System Requirement

The Gio is based on Three.js and native browser technologies, does not require othre plugins. So you needs to install Three.js and Gio.js to create your own Gio globe.

We test our software on three.js and many browser, we can ensure that our software can run well on the version below

Threejs version: v1.1.1

| Brand	Versions |  versions supported |
|:---:|:---|
|Internet Explorer | 1.0+  |
| Firefox  | 1.0+  |
|  Chrome |  1.0+ |
|  Safari | 1.0+  |
|  Opera | 1.0+  |
|  iOS (Safari) | 1.0+  |
|  Android Browser | 1.0+  |



------

### Install

you can directly download the javascript file or download from npm, yarn, or bower. You must install three.js in the meantime

1 directly download the files

include the javascript files in the &lt;head&gt; section of your web page as shown below

    <script src="three.min.js"></script>
    <script src="gio.min.js"></script>

2 install from Npm 

start by install Gio as a node module and save it as a dependency in your package.json

    npm install gio --save

load Gio with require

var Gio = require('gio')

// Load module after Gio is loaded
require('gio/module/exporting')(Gio)

? 这块怎么写？

reference link:
https://www.highcharts.com/docs/getting-started/install-from-npm

3 install from yarn


reference link:
https://www.highcharts.com/docs/getting-started/install-from-bower

4 install from bower

5 Get Started

Now you are ready to use Gio, see your first Gio Globe to get started.


---

###Your first Gio Globe

With Threejs and Giojs included in your webpage, you are ready to create your first Gio Globe. We will start off by creating a globe in basic style.

1 add a div in your webpage. Give in an id and set a specific width and height which will be the width and height of the Globe Scene

        <div id="globeArea" style="width: 200px; height: 200px"></div>
        
2 A Gio Globe is initialized by adding the Javascript tag, "&lt;script&gt;&lt;/script&gt;", anywhere in a webpage, containing the folling code, the div in the "1" part is reference it this area.
    


         $(function () { 
            
                // get the container to hold the IO globe
                var container = document.getElementById( "globalArea" );
            
                // create controller for the IO globe, input the container as the parameter
                var controller = new GIO.Controller( container );
            
                // use addData() API to add the the data to the controller
                controller.addData( data );
            
                // call the init() API to show the IO globe in the browser
                controller.init();
            }


The code above uses the JQuery way to launching code on document ready, but this can be replace by other onready handlers


3  Now you will see this 3D globe on your webpage


---

###Explain Last Document


---