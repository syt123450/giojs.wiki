## Basic Elements

 - Below is an image describing the basic concepts in a globe.
<br/>**==> Modify To ==>**<br/>
The image below shows the basic concepts in a globe.

- the whole surface of the globe.
<br/>**==> Modify To ==>**<br/>
Globe surface or the surface of the sphere.

- the curve that connects two countries which related by some data. 
<br/>**==> Modify To ==>**<br/>
Curves for data visualization between different regions.

- the background which behind the globe.
<br/>**==> Modify To ==>**<br/>
Background of the scene.

- the circle of light around the globe.
<br/>**==> Modify To ==>**<br/>
Halo or back light of the globe.

- the area on the surface which represents one specific country.
<br/>**==> Modify To ==>**<br/>
Areas on the [Surface](#surface) used to separate different regions.

- the area on the surface which represents the ocean of the earth.
<br/>**==> Modify To ==>**<br/>
Areas of oceans.

- the small window that monitors the performance of Three.js.
<br/>**==> Modify To ==>**<br/>
Status gadget for Three.js

---

### Surface

 - The surface including [Country](#country) and [Ocean](#ocean). The default color scheme is `0xffffff`. The color scheme can be set through [configure()](#configure-api) as shown in the example below:

```
controller.configure({
	color: {
        surface: 0xff0000
    }
});
```

Or it can be changed dynamically using [setSurfaceColor()](#setSurfaceColor).
<br/>**==> Modify To ==>**<br/>
The **Surface** is the part used to represent different regions of the globe and is used to interact with the user. It has two parts: [Country](#country) and [Ocean](#ocean).<br/>
The color scheme is used to represent the basic color of the Surface. The default color scheme of the Surface is `0xffffff`.<br/>
You can set the color scheme by [configure()](#configure-api) as shown below: 

```
controller.configure({
	color: {
        surface: 0xff0000
    }
});
```

You can also changed the color scheme dynamically by [setSurfaceColor()](#setSurfaceColor).


### Country

- Each Country corresponds to a specific code in [CountryData](https://github.com/syt123450/Gio.js/blob/master/src/countryInfo/CountryData.js). Depending on data availability and user activity, a Country can be in the following states:
<br/>**==> Modify To ==>**<br/>
The **Country** is used to represent different regions on the [Surface](#surface). Each Country is specified in the [CountryData](https://github.com/syt123450/Gio.js/blob/master/src/countryInfo/CountryData.js).<br/>
Based on user activity and data availability, a Country could have different states:

- When the user clicks on a Country, it is highlighted and becomes selected. The country is called a **selected** country.
<br/>**==> Modify To ==>**<br/>
When a Country is clicked, it is then highlighted and changes to a **Selected** state. The Country is called a **Selected** Country.

- The color of Selected country can be set through [configure()]() as follows:
<br/>**==> Modify To ==>**<br/>
You can change the **Selected** color by [configure()]():

- Or it can be changed dynamically with [setSelectedColor()]().
<br/>**==> Modify To ==>**<br/>
You can also change by [configure()]():

- Those countries connected to the selected country through 'in line' or 'out line' are called **related** countries.
<br/>**==> Modify To ==>**<br/>
Other Countries that connected to the Selected through lines are called in **Related** state.

- The brightness of related countries can be set through [configure()]() as follows:
<br/>**==> Modify To ==>**<br/>
You can change the brightness of the **Related** by [configure()]():

- Or it can be changed dynamically with [ adjustRelatedBrightness()](). Default value: 0.5
<br/>**==> Modify To ==>**<br/>
The default brightness is `0.5`. You can also change dynamically by [ adjustRelatedBrightness()]().

- All other countries appear in the input dataset but are not 'selected' or 'related' are called 'mentioned'.
<br/>**==> Modify To ==>**<br/>
All other Countries from the input data (not the CountryData) which are neither 'Selected' nor 'Related' are called **Mentioned**.

- The Color of Mentioned country can be set to be brighter than Unmentioned country with [ligtenMentioned(true)](); to disable this feature use [ligtenMentioned(false)]().
<br/>**==> Modify To ==>**<br/>
[ligtenMentioned()]() can be used to brighten or not the color of **Mentioned** Country.

- The brightness of Mentioned country can be set through [configure()] as follow:
<br/>**==> Modify To ==>**<br/>
You can modify [configure()] to change the brightness of **Mentioned** Country:

- Or it can be modified dynamically with [adjustMentionedBrightness()]() when [ligtenMentioned(true)]() is called. Default value: 0.5
<br/>**==> Modify To ==>**<br/>
The default brightness is `0.5`. You can also change dynamically by [adjustMentionedBrightness()]() when when [ligtenMentioned(true)]().

- Countries in  [CountryData](https://github.com/syt123450/Gio.js/blob/master/src/countryInfo/CountryData.js) but not in the input data are called 'Unmentioned'.
<br/>**==> Modify To ==>**<br/>
Countries in  [CountryData](https://github.com/syt123450/Gio.js/blob/master/src/countryInfo/CountryData.js) but not in the input data are called **Unmentioned**. (这句只改了加粗最后的 Unmentioned)

- When a country is set to unclickable, it will be not highlighted when clicked and it will be cause the globe to rotate. (Normally after a country has been clicked, the globe will turn and let the clicked country facing the user.).
<br/>**==> Modify To ==>**<br/>
When a Country is set to **Unclickable** state, it won't respond to any user activity. For example, the region can't be highlighted and can't trigger the auto-rotation of the globe. (When a Country with other states is clicked, it can trigger the globe to rotate to face to the user.)

- Unmentioned countries can be set to 'unclickable' through [disableUnmentioned(true)](#disableunmentioned). To disable this feature call [disableUnmentioned(false)](#disableunmentioned).
<br/>**==> Modify To ==>**<br/>
**Unmentioned** Country can be set to **Unclickable** by [disableUnmentioned(true)](#disableunmentioned).</br>
You can always disable the feature by calling [disableUnmentioned(false)](#disableunmentioned).
