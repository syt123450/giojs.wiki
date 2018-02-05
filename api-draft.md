# GIO document

标签（空格分隔）： 未分类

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

![屏幕快照 2018-01-28 上午4.05.27.png-527.7kB][1]


---

###Explain Last Document


---

## Basic Concept

To get to understand what the Gio globe is and how to design your own Gio globe, it is important to understand the various parts or concepts of a Gio globe, below is an image and a description of the main concepts for a Gio globe.

// insert image here

Surface

Is the whole earth surface which can be seen in browser.

See [Surface](#surface) for more information

Line

Is the line which connection two countries which defined has relationship in data.

See [Line](#line) for more information

Background

Is the background which behind the earth.

See [Background](#background) for more information

Halo

Is circle of light which look like the outline of the earth

See [Halo](#halo) for more information

Country

Is the area on the surface which represent one specific country

See [Country](#country) for more information

Ocean

Is the area on the surface which represent ocean of the earth

See [Ocean](#ocean) for more information

---

###Surface

// insert image here

The surface represents the earth's surface, the surface including [country](#country) and [ocean](#ocean), the default color of the surface is 0xffffff.
You can configure the color of the surface before the init() function called or modified dynamically after render.

The color of the surface can be set or update through configure (The example is the part of Json configure for configure API, for the full use of configure API see [configure API](#configure-api)):

    color: {
        surface: 0xFF0000
    }

The color of the surface can also be modified dynamically by [setSurfaceColor()](#setSurfaceColor) API.

---

###Line

// insert image here

The line shows the connection and the in or out relationship between two countries which defined in the dataset. The line has two kinds: "in line" and "out line". The "in line" for a [selected country](#country) means that the selected country defined in the dataset is "i", the "out line" for a selected country means that the selected country defined in the dataset is "e".

The default color of "in line" is 0x154492, the default color of "out line" is 0xdd380c.

The color of the lines can be defined the "in line" color or "out line" color or color of each lines. The color can be set or update before init() function called or after render.

The color of lines can be set or update through configure (The example is the part of Json configure for configure API, for the full use of configure API see [configure API](#configure-api)):

    color: {
        in: 0xFF0000,
        out: 0x00FF00
    }
    
The color of the lines can also be modified dynamically by [setInLineColor()](#setInLineColor) API and [setOutLineColor()](#setOutLineColor) API.

You can set each line defined in data set through defined lines directly in the dataset with the data (The example is part of the json data, for the full guide of how to define json data, see [working with data](#working-with-data))

    {
        "e": "CN",
        "i": "US",
        "v": 100000,
        "inColor": "#0000FF",
        "outColor": "#00FF00"
      }

---

###Background

// insert image here

The background is the area "behind" the earth, the default color of the background is "0x000000", you can set the color of background before init() function called or after render.

The color of the background can be set or update through configure (The example is the part of Json configure for configure API, for the full use of configure API see [configure API](#configure-api))

    color: {
        background: 0x0000FF
    }

The color of the lines can also be modified dynamically by [setBackgroundColor()](#setbackgroundcolor) API

---

###Halo

// insert image here

Is circle of light which look like the outline of the earth, the default color of halo is 0xFFFFFF, you can set the color of halo before init() function called or after render.

The color of the background can be set or update through configure (The example is the part of Json configure for configure API, for the full use of configure API see [configure API](#configure-api))

    color: {
        halo: 0xFF0000
    }

The color of the halo can also be modified dynamically by [setHaloColor()](#sethalocolor) API

---

###Country

// insert image here

The country ss the area on the surface which represent one specific country. There is three specific "type" of country defined in our Gio: selected country, related country, and mentioned country. We will introduce these three types seperately later.

selected country
The selected country is the highlighted one, the Gio globe will show the "in line" and the "out line" of the selected country. When user click the country on the earth, the country will become selected country. The defalut color of the selected country is the same as the surface color, however, you can set different color for selected country. You can set the color of selected country before init() function called or after render.

the selected country color can be set or update through configure(The example is the part of Json configure for configure API, for the full use of configure API see [configure API](#configure-api))

    color: {
        selected: 0xFF0000
    }

The color of selected country can also modified dynamically by [setSelectedColor()](#setselectedcolor) API

related country
The related country is the country which related to selected country. When user click the selected country, we will show "in line" and "out line" of the selected country, the country connected by lines with selected country is defined as the related country. 

You can adjust the brightness of the related country, the brightness range is 0 - 1, the default brightness is 0.5, the brightness can be set or update through configure (The example is the part of Json configure for configure API, for the full use of configure API see [configure API](#configure-api))

    brightness: {
        related: 0.8
    }

the brightness of related country can also be modified dynamically by [adjustRelatedBrightness()](#adjustrelatedbrightness) API

mentioned country

The mentioned country is the country which is mentioned in the input data. 

You can let unmentioned country "unclickedable" through [disableUnmentioned(true)](#disableunmentioned) which means that when the country is clicked but it is not mentioned in the input data, it will not be highlight and the earth will not rotate to this country. You can also close this function by API [disableUnmentioned(false)](#disableunmentioned)

You can let the unmentioned country brighter than the country which is not mentioned in input data through [ligtenMentioned(true)](#lightenmentioned), can close this function by [ligtenMentioned(false)](#lightenmentioned), and you can adjust the brightness of the mentioned country when lightenMentioned(true) is set, the default brightness of the mentioned country is 0.5, the brightness can be set through configure or [adjustMentionedBrightness](#adjustmentionedbrightness) API

---

###Ocean

// insert image here

The ocean object is the ocean area on the earth, the ocean is the most dart area on the earth, the default brightness of the ocean is 0.5, you can adjust the brightness of the ocean through configure or [adjustOceanBrightness](#adjustoceanbrightness) API.

---

###Stats

// insert image here

The "stats" is a performance monitor for Three.js, if you are interested in it, you can see more information about stats from its [github](https://github.com/mrdoob/stats.js/). As our Gio globe is an open source library based on Three.js, so you may be want to add stats to your scene, you can use the [enableStats()](#enablestats) to add the stats panel in the left-top corner.

---

##Configuration

By using Gio, you can easily create Gio globe in your own style. Before you start to create your own globe, it is important to know how to configure the globe, basically, there is three way to configure, you can click the link below to see the detailed information:

* [constructor configure](#constructor-configure)
* [configure API](#configure-api)

---

###Constructor Configure

When you create the controller of the globe, you can add a JSON as a constructor parameter to configure the globe in the meantime. The basic usage of the constructor configure is as shown below:

    var globe = new Gio.controller(container, configure) 

The configure parameter is like: 

    var configure = {
        color: {
            surface: 0xFF0000
        }
    }

The full set (set all configure parameter which can be set ) of the configure parameter is like:


    var configure = {
    
        control: {
    
            stats: false,
            disableUnmentioned: false,
            lightenMentioned: false,
            inOnly: false,
            outOnly: false,
            initCountry: "CN",
            halo: true
            
        },
    
        color: {
    
            surface: 0xffffff,
            selected: null,
            in: 0x154492,
            out: 0xdd380c,
            halo: 0xffffff,
            background: null
    
        },
    
        brightness: {
        
            ocean: 0.5,
            mentioned: 0.5,
            related: 0.5
    
        },
    
        resource: {
        
            loading: null
    
        }
        
    }

Explanation of the parameter:

| parameter |  default | Description |
|:---:|:---|
|control.stats | false  | 
| control.disableUnmentioned  | false  |
| control.lightenMentioned |  false |
| control.inOnly | false  |
| control.outOnly | false  |
| control.initCountry | "CN"  |
| control.halo | true  |
| color.surface | 0xffffff  |
| color.selected | null  |
| color.in | 0x154492 |
| color.out | 0xdd380c  |
| color.halo | 0xffffff  |
| color.background | null  |
| brightness.ocean | 0.5  |
| brightness.mentioned | 0.5 |
| brightness.related | 0.5 |
| resource.loading | null  |



---

###Configure API

You can use configure API to configure the controller, the basic usage of the configure API is as shown below:

    controller.configure(configure)
    
the parameter of the configure API is the same as the parameter of the constructor function, see more information about the parameter in [constructor paramater](#constructor-configure).

---

##Object Design API

The Object Design API are a group of API used to control the object (show or hide), we implement live demo and provide jsfiddle online editor for you to understand and try for each API, you can click the link below to see the detail explanation of each API.

* [setInitCountry](#111)
* [lightenMentioned](#111)
* [disableUnmentioned](#111)
* [showInOnly / showOutOnly](#111)
* [addHalo / removeHalo](#111)
* [enableStats / disableStats](#111)

---

###setInitCountry

Through this API, you can set the [init country](#country) which will be selected, the default country which will be selected is China. The globe will rotate the init country to the front which it is initialized.

The basic usage of this API is as shown below:

    // change the init country from China to the united states
    controller.setInitCountry("US");

From the screen show below, you can see the effect of setInitCountry("US"). The compare effect and source code can alse be seen in live demo.

// insert the default globe screen shot here

the default initial country

// insert the setInitCountry("US) globe screen shot here

setInitCountry("US")

---

###lightenMentioned

Throught this API, the [mentioned country](#country) can be lightened, the mentioned country will not be lighten as default. It will look a little brighter than the countries which are not mentioned in the input data.

The basic usage of this API is as shown below:

    controller.lightenMentioned(true);

You can also close this function by setting the parameter to false:

    controller.lightenMentioned(false);
    
From the screen shots below, you can see the effect of  lightenMentioned(true) and lightenMentioned(false). The compare effect and source code can also be seen in live demo.

// insert lightenMentioned(true) picture here

lightenMentioned(true)

// insert lightenMentioned(false) picture here

lightenMentioned(false)

---

###disableUnmentioned

Through this API, you can set the [unmentioned country](#country) can not be selected, the unmentioned country can be selected as default. It means that if you set this attribute, when click the  unmentioned country, it will not trigger the click event(the country will not become selected and the globe will not rotate to that country). 

The basic usage of this API is as shown below:

    controller.disableUnmentioned(true)

You can also close this function by setting the parameter to false

    controller.disableUnmentioned(false)

From the live demo, you can see the effect of this API

---

###showInOnly / showOutOnly

Through these two API, you can let the globe show only in [lines or  out lines](#line) for [selected country](#selected-country). The globe will show both in lines and outlines as default.

The basic usage of the showInOnly API is as shown below:

    controller.showInOnly(true);
    
You can coose this function by setting the parameter to false:

    controller.showInOnly(false);

The basic usage of the showOutOnly API is as shown below:

    controller.showOutOnly(true);

You can close this function by setting the parameter to false:

    cotnroller.showOutOnly(false);

From the screen shots below, you can see the showInOnly and showOutOnly compare with the normal globe. The compare effect and source code can also been seen in live demo.

// insert the picture of nomal globe here

the default globe

// insert the picture of showInOnly globe here

showInOnly globe

// insert the picture of showOutOnly globe here

showOutOnly globe

---

###addHalo / removeHalo

Through these two API, you can control the show or hide of [halo](#halo). The globe will show halo as default.

You can show and define the color of the halo by calling the addHalo() API, the basic usage of this API is as shown below:

    controller.addHalo(0xFF0000);

You can hide the halo by calling the removeHalo() API, the basic usage of this API is as shown below:

    controller.removeHalo();

From the screen shots below, you can see the effect of these two API. The compare effect can also been seen in live demo.

// insert addHalo picture here

addHalo() or default

// insert removeHalo picture here

removeHalo()

---

###enableStats / disableStats

Through these two API, you can show or hide the [stats](#stats) object. The globe scene will not show "stats" as default. Before using these two API, you must include the stats library in the &lt;header&gt;, as shown below:

    <header>
        <script src="stats.min.js"></script>
    </header>

The enableStats() API will be used like this:

    controller.enableStats();
    
The disableStats() API will be used like this:

    controller.disableStats();
    
From the screen shots below, you can see the effect of these two API. The compare effect can alse been seen in live demo.

// insert enableStats picture here

enableStats()

// insert disasbleStats / default picture here

disableStats()
    
---

##Color and Style API

The color and style API are API used to customize the style of globe (including color and brightness). You can defined and various part of the Gio globe, for example, surface, selected country, lines, halo, and so on. Each section of this part contain one explanation of the API, you can see live demo and edit it in jsfiddle, you can click the links below to see each API.

* [setStyle](#11)
* [setSurfaceColor](#11)
* [setSelectedColor](#11)
* [setExportColor](#11)
* [setImportColor](#11)
* [setHaloColor](#11)
* [setBackgroundColor](#11)
* [adjustOceanBrightness](#11)
* [adjustRelatedBrightness](#11)
* [adjustMentionedBrightness](#11)

---

###setStyle

The Gio has some pre-defined "style", each style contains a suit of color, you can use setStyle API to set the style to the Gio globe. The basic usage of the setStyle API is as shown below:

    controller.setStyle("magic");

The following screen shot shows what the style look like and its names, you can replace the paramater "magic" with the name below and set the style of globe to it.

// screen shot of the style

style name: "magic"

---

###setSurfaceColor

Through setSurfaceColor API, you can change the [surface](#surface) color of the Gio globe. The default color of the surface is #FFFFFF. The basic usage of setSurfaceColor API is as shown below:

    // the parameter can be a string like "#FF0000" or a hex number 0xFF0000
    controller.setSurfaceColor("#FF0000");
    //controller.setSurfaceColor(0xFF0000);

From the screen shots below, you can see the effect of the setSurfaceColor API, you can also see these it live demo and try this API in jsfiddle.

// insert basic style globe picture

basic globe

// insert setSurfaceColor globe picture

setSurfaceColor("#FF0000") globe

---

###setSelectedColor

Through setSelectedColor API, you can change the color of [selected Country](#country), the default color of the selected country is the same as the surface color, just brighter and you can set it different to highlight the selected country.

The basic usage of setSelectedColor is as shown below:

    // the parameter can be a string like "#FF0000" or a hex number 0xFF0000
        controller.setSelectedColor("#FF0000");
        //controller.setSelectedColor(0xFF0000);

From the screen shots below, you can see the effect of the setSelectedColor API, you can also see these it live demo and try this API in jsfiddle.

// insert basic style globe picture

basic globe

// insert setSelectedColor globe picture

setSelectedColor("#FF0000") globe

---

###setExportColor

Through setExportColor API, you can change the color of [out line](#line), the default color of out line is 0xdd380c.

The basic usage of setExportColor is as shown below:

    // the parameter can be a string like "#FF0000" or a hex number 0xFF0000
        controller.setExportColor("#FF0000");
        //controller.setExportColor(0xFF0000);

From the screen shots below, you can see the effect of the setExportColor API, you can also see these in live demo and try this API in jsfiddle.

// insert basic style globe picture

basic globe

// insert setExportColor globe picture

setExportColor("#FF0000") globe


---

###setImportColor

Through setImportColor API, you can change the color of [in line](#line), the default color of out line is 0x154492.

The basic usage of setImportColor is as shown below:

    // the parameter can be a string like "#FF0000" or a hex number 0xFF0000
        controller.setImportColor("#FF0000");
        //controller.setImportColor(0xFF0000);

From the screen shots below, you can see the effect of the setImportColor API, you can also see these in live demo and try this API in jsfiddle.

// insert basic style globe picture

basic globe

// insert setImportColor globe picture

setImportColor("#FF0000") globe

---

###setHaloColor

Through setHaloColor API, you can change the [Halo](#halo) color, the default color of halo is 0xFFFFFF.

The basic usage of setHaloColor is as shown below:

    // the parameter can be a string like "#FF0000" or a hex number 0xFF0000
    controller.setHaloColor("#FF0000")
    //controller.setHaloColor(0xFF0000);
    
From the screen shots below, you can see the effect of the setHaloColor API, you can also see these in live demo and try this API in jsfiddle.

// insert basic style globe picture

basic globe

// insert setHaloColor globe picture

setHaloColor("#FF0000") globe

---

###setBackgroundColor

Through setBackgroundColor API, you can change the [background](#background) color, the default color of background is 0x000000.

The basic usage of setBackgroundColor is as shown below:

    // the parameter can be a string like "#FF0000" or a hex number 0xFF0000
        controller.setBackgroundColor("#FF0000")
        //controller.setBackgroundColor(0xFF0000);

From the screen shots below, you can see the effect of the setBackgroundColor API, you can also see these in live demo and try this API in jsfiddle.

// insert basic style globe picture

basic globe

// insert setBackgroundColor globe picture

setBackgroundColor("#FF0000") globe

---

###adjustOceanBrightness

Through adjustOceanBrightness API, you can change the brightness of the [ocean](#ocean), the range of the brightness is [0, 1], the default brightness of the ocean is 0.5.

The basic usage of the adjustOceanBrightness is as shown below:

    controller.adjustOceanBrightness(0.8);

From the screen shots below, you can see the effect of the adjustOceanBrightness API, you can also see these in live demo and try this API in jsfiddle.

// insert basic style globe picture

basic globe

// insert adjustOceanBrightness globe picture

adjustOceanBrightness(0.8) globe


---

###adjustRelatedBrightness

Through adjustRelatedBrightness API, you can change the brightness of the [related country](#country), the range of the the brightness is [0, 1], the default brightness of the related country is 0.5.

The basic usage of the adjustRelatedBrightness is as shown below:

    controller.adjustRelatedBrightness(0.8);

From the screen shots below, you can see the effect of the adjustRelatedBrightness API, you can also see these in live demo and try this API in jsfiddle.

// insert basic style globe picture

basic globe

// insert adjustRelatedBrightness globe picture

adjustRelatedBrightness(0.8) globe

---

###adjustMentionedBrightness

Through adjustMentionedBrightness API, you can change the brightness of the [mentioned country](#country), the range of the the brightness is [0, 1], the default brightness of the mentioned country is 0.5.

The basic usage of the adjustMentionedBrightness is as shown below:(as mentioned country will not be highlight as default, so if you want to adjust mentioned country's brightness country, you need to lighten mentioned country by call the lightenMentioned(true), see more about [lightenMentioned](#lightenmentioned))

    controller.lightenMentioned(true);
    controller.adjustMentionedBrightness(0.8);

From the screen shots below, you can see the effect of the adjustMentionedBrightness API, you can also see these in live demo and try this API in jsfiddle.

// insert basic style globe picture

basic globe

// insert adjustMentionedBrightness globe picture

adjustMentionedBrightness(0.8) globe

---

##Working with Data



---

###addData

---

###addDataAsync

---

###liveLoad

---

###set line color from data

---

###Data flatten

---

##Callback

---

###onCountryPicked

---

##Advanced Feature

---

###function chain

---

###switchCountry

  [1]: http://static.zybuluo.com/syt/28rp7nl2e00fp0vhshmbuf75/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-01-28%20%E4%B8%8A%E5%8D%884.05.27.png