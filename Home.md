Welcome to the LibCustomGlow wiki!

Changes:
Updated Pixel Glow:

![Updated Pixel Glow](https://i.imgur.com/lqXTkDC.gif)

Added new glow:

![New Glow](https://i.imgur.com/bbQiRzL.gif)

Added bling:

![Bling](https://i.imgur.com/e9X5DJw.gif)

Too many options!![](https://i.imgur.com/F7QkqCY.png)

For ease of use options are passed as a table. All fields are optional, missing fields will be used from default template

***

![Updated Pixel Glow](https://i.imgur.com/lqXTkDC.gif)
### Pixel Glow
GradientPixelGlow_Start(region, options)
Options for updated Pixel Glow (function name is temporary)
* template -- string, name of template (at the moment only default)
* N -- Number of lines
* th -- Thickness of lines
* length -- length of lines, it can change depending on region size and is restricted by shortest side
* frequency --Frequency of pulsations
* color = {r, g, b, a} --Color of lines 
* gradient {color1, color2, ... colorN} --Sets gradient along the perimeter starting from topright corner
* gradientFrequency --Gradient rotation frequency
* startBling --Show bling at start, boolean
* repeatBling --Repeat bling when glow is reapplyed, boolean
* forceEnd --End without waiting for the period, boolean
* fadeDuration --duration to fade if not forcefully ended
* blingOptions --Options for bling, table, look bling options
* key --Key, allows to apply multiple glows
* xOffset
* yOffset
* frameLevel = nil

PixelGlow_Stop(region, key, force)
* force stops the glow without waiting for the period


***

![New Glow](https://i.imgur.com/bbQiRzL.gif)
### New Glow
BorderPulse_Start(region, options)
Options for new glow (BorderPulse temporary name):
* template -- string, name of template (at the moment only default)
* N -- Number of lines, one, two or four
* th -- Thickness of lines
* startPoint --Any of 8 points except "CENTER", string
* clockwise --Direction of rotation, boolean
* mirror -- Mirror the lines, boolean
* frequency --Frequency of pulsations
* sine --Changes lin movement to be sinusoidal
* color = {r, g, b, a} --Color of lines 
* gradient {color1, color2, ... colorN} --Sets gradient along the perimeter starting from topright corner
* gradientFrequency --Gradient rotation frequency
* startBling --Show bling at start, boolean
* repeatBling --Repeat bling when glow is reapplyed, boolean
* forceEnd --End without waiting for the period, boolean
* blingOptions --Options for bling, table, look bling options
* key --Key, allows to apply multiple glows
* xOffset
* yOffset
* frameLevel = nil
BorderPulse_Stop(region, key, force)
* force stops the glow without waiting for the period


***







