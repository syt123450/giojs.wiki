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