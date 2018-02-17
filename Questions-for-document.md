https://github.com/syt123450/Gio.js/wiki/Basic-Elements
## Basic Concepts/Elements
1. 目前在playground里surface 决定的其实是related country和国境线的颜色。概念有点误导。


还包括海洋颜色(如果海洋的亮度设置为1的话，看起来会有一点颜色)

还有分两种情况：
* 如果设置了selectedColor,那么selected Country的颜色就会surface颜色不一样
* 如果没有设置selectedColor,那么selected Country的颜色就会和surface颜色一样，在这种情况下，surface也决定了selected color

2. 海洋的颜色（非亮度）可以设置吗？


理论上是可以的，不过需要改webgl，个人思路是给webgl中低于某个值得区域传入一个新的颜色，感觉可以之后再研究一下

3. Api Rename
- controller.configure() => controller.setConfig()
- setSelectedColor => setColorOfSelectedCountry()
- disableUnmentioned() => setUnmentionedUnclickable()
- lightenMentioned -> lightenMentionedCountry()


4. Will Three.js automatically installed with 'npm install gio.js'?

5. ligtenMentioned(true) -> makeMentionedBrighter()

6. 默认的mentioned country亮度是和unmentioned一样吗？

7. disableUnmentioned(false) -> enableUnmentioned()