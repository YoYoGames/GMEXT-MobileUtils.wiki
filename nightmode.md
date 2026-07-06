<a id="top"></a>

# **Night Mode**

This module reports whether the device is using light or dark (night) mode on **Android** and **iOS**.

## Functions

The following function is provided:

* [mobile_utils_night_mode_check](nightmode#mobile_utils_night_mode_check)

## Constants

The following constant is used by this module:

* [MobileUtilsNightMode](nightmode#mobileutilsnightmode)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_night_mode_check

This function returns the device's current interface style (light or dark / night mode).

The returned value is a member of the [MobileUtilsNightMode](nightmode#mobileutilsnightmode) enumeration.

<br>

**Syntax:**

> ```gml
> mobile_utils_night_mode_check()
> ```

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The current night-mode state

<br>

**Example:**

```gml
switch (mobile_utils_night_mode_check())
{
    case MobileUtilsNightMode.Dark:      _str = "Dark";      break;
    case MobileUtilsNightMode.Light:     _str = "Light";     break;
    case MobileUtilsNightMode.Undefined: _str = "Undefined"; break;
}
draw_text(x, y, _str + " Mode");
```
The code above reads the current night-mode state and draws it on screen.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtilsNightMode

This enumeration contains the possible interface styles returned by [mobile_utils_night_mode_check](nightmode#mobile_utils_night_mode_check).

<br>

|Member|Description|
|----|----|
|`Dark`|The device is in dark (night) mode.|
|`Light`|The device is in light mode.|
|`Undefined`|The interface style could not be determined.|

<br>


---
