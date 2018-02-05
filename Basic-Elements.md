---

## Basic Concept

To get to understand what the Gio globe is and how to design your own Gio globe, it is important to understand the various parts or concepts of a Gio globe, below is an image and a description of the main concepts for a Gio globe.
- [Surface](#surface)
- [Line](#line)
- [Background](#background)
- [Halo](#halo)
- [Country](#country)
- [Ocean](#ocean)
- [Stats](#stats)

// insert image here

---

### Surface

// insert image here

The surface including [country](#country) and [ocean](#ocean) and its default is `0xffffff`. The color of the surface can be configure using [configure API](#configure-api) by setting the following attribute before `init()` is called.

```javascript
color: {
    surface: 0xffffff
}
```
Or it can be modified dynamically using [setSurfaceColor()](#setSurfaceColor) API.

---

### Line

// insert image here

The line shows the connection and the in or out relationship between two countries which defined in the dataset. The line has two kinds: "in line" and "out line". The "in line" for a [selected country](#country) means that the selected country defined in the dataset is "i", the "out line" for a selected country means that the selected country defined in the dataset is "e".

The default color of "in line" is ![#154492](https://placehold.it/15/154492/000000?text=+) `0x154492`, the default color of "out line" is ![#dd380c](https://placehold.it/15/dd380c/000000?text=+) `0xdd380c`.

<span style="color:#FF0000">some *blue* text</span>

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

### Background

// insert image here

The background is the area "behind" the earth, the default color of the background is "0x000000", you can set the color of background before init() function called or after render.

The color of the background can be set or update through configure (The example is the part of Json configure for configure API, for the full use of configure API see [configure API](#configure-api))

    color: {
        background: 0x0000FF
    }

The color of the lines can also be modified dynamically by [setBackgroundColor()](#setbackgroundcolor) API

---

### Halo

// insert image here

Is circle of light which look like the outline of the earth, the default color of halo is 0xFFFFFF, you can set the color of halo before init() function called or after render.

The color of the background can be set or update through configure (The example is the part of Json configure for configure API, for the full use of configure API see [configure API](#configure-api))

    color: {
        halo: 0xFF0000
    }

The color of the halo can also be modified dynamically by [setHaloColor()](#sethalocolor) API

---

### Country/ Area

// insert image here
Each Country/Area has is corresponding to a specific code in xxxx. Depending on data available and user activity, a Country/Area can be in three different states:

- `Selected`
When user clicks on a country, it will become selected and be highlighted.

- `Related`
Those countries connected to the selected country through 'in line' or 'out line' are called related countries.

- `Menationed`
All other countries appear in the input dataset but are not 'selected' or 'related' are called 'mentioned'.

- `Unmentioned`
Countries in xxx but not in the input data are called 'Unmentioned'. Unmentioned countries can be set to 'unclickable' through [disableUnmentioned(true)](#disableunmentioned).

- `Unclickable`
When a country is set to unclickable, it will be not highlighted when clicked and it will be cause the globe to rotate. (Normally after a country has been clicked, the globe will turn and let the clicked country facing the user.) [disableUnmentioned(false)](#disableunmentioned)???????

You can let the unmentioned country brighter than the country which is not mentioned in input data through [ligtenMentioned(true)](#lightenmentioned), can close this function by [ligtenMentioned(false)](#lightenmentioned), and you can adjust the brightness of the mentioned country when lightenMentioned(true) is set, the default brightness of the mentioned country is 0.5, the brightness can be set through configure or [adjustMentionedBrightness](#adjustmentionedbrightness) API

---

### Ocean

// insert image here

The ocean object is the ocean area on the earth, the ocean is the most dart area on the earth, the default brightness of the ocean is 0.5, you can adjust the brightness of the ocean through configure or [adjustOceanBrightness](#adjustoceanbrightness) API.

---

### Stats

// insert image here

The "stats" is a performance monitor for Three.js, if you are interested in it, you can see more information about stats from its [github](https://github.com/mrdoob/stats.js/). As our Gio globe is an open source library based on Three.js, so you may be want to add stats to your scene, you can use the [enableStats()](#enablestats) to add the stats panel in the left-top corner.

---