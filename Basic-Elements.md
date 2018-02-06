---

## Basic Concept

To get to understand what the Gio globe is and how to design your own Gio globe, it is important to understand the various parts or concepts of a Gio globe, below is an image and a description of the main concepts for a Gio globe.
- [Surface](#surface)
- [Country](#country)
- [Line](#line)
- [Ocean](#ocean)
- [Background](#background)
- [Halo](#halo)
- [Stats](#stats)

// insert image here

---

### Surface

![surface-mage](http://via.placeholder.com/350x150)

The surface including [country](#country) and [ocean](#ocean) and its default is `0xffffff`. The color of the surface can be configure using [configure()](#configure-api) before `init()` is called or it can be modified dynamically using [setSurfaceColor()](#setSurfaceColor).


---

### Country

![country-image](http://via.placeholder.com/350x150)

Each Country has is corresponding to a specific code in xxxx (filename). Depending on data available and user activity, a Country can be in the following states:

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


---

### Line

![line-image](http://via.placeholder.com/350x150)

Line is used to visualize the data flow between two countries. For [selected country](#country), the line with data (???) flow into it is called "in line" and the line with data flow out of it is called "out line". As it is shown in the image above, the default color of "in line is" ![in-line](https://placehold.it/15/154492/000000?text=+) `0x154492` and ![out-line](https://placehold.it/15/dd380c/000000?text=+) `0xdd380c` for "out-line".

To modify the color of line, please refer to [configure API](#configure-api) and [setInLineColor()](#setInLineColor) and [setOutLineColor()](#setOutLineColor).


// 下面这一块删掉，放到configuration里一起讲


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

![background-mage](http://via.placeholder.com/350x150)

The background is the area "behind" the earth, the default color of the background is ![background](https://placehold.it/15/000000/000000?text=+) `0x000000`. Background color can be set through [configure()](#configure-api) or [setBackgroundColor()](#setbackgroundcolor).

---

### Halo

![halo-mage](http://via.placeholder.com/350x150)

Halo is the circle of light around the earth. Its default color is ![halo](https://placehold.it/15/ffffff/000000?text=+) `0xffffff`. The color can be set through [configure()](#configure-api) or modified dynamically by [setHaloColor()](#sethalocolor).

---

### Ocean

![ocean-mage](http://via.placeholder.com/350x150)

The ocean object is the ocean area on the earth, the ocean is the most dart area on the earth, the default brightness of the ocean is 0.5, you can adjust the brightness of the ocean through configure or [adjustOceanBrightness](#adjustoceanbrightness) API.

---

### Stats

![stats-mage](http://via.placeholder.com/350x150)

The "stats" is a performance monitor for Three.js, if you are interested in it, you can see more information about stats from its [github](https://github.com/mrdoob/stats.js/). As our Gio globe is an open source library based on Three.js, so you may be want to add stats to your scene, you can use the [enableStats()](#enablestats) to add the stats panel in the left-top corner.

---