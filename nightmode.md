<a id="top"></a>

# **Night Mode**

This module provides functionality related to night mode.

## Functions

These are the functions in this module:

* [MobileUtils_NightMode_Check](nightmode#mobileutils_nightmode_check)

## Constants

These are the constants in this module:

* [MobileUtils_NightMode](nightmode#mobileutils_nightmode)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_NightMode_Check

This function returns the night mode setting of the device.

<br>

**Syntax:**

> ```gml
> MobileUtils_NightMode_Check()
> ```

<br>

 <br>

<br>

**Returns:**

> [MobileUtils_NightMode](nightmode#mobileutils_nightmode)

<br>

**Example:**

```gml
var _mode = MobileUtils_NightMode_Check();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_NightMode

This set of constants represents the night mode setting.

These constants are referenced by the following functions:

* [MobileUtils_NightMode_Check](nightmode#mobileutils_nightmode_check)

<br>

|Member|Description|
|----|----|
|`MobileUtils_NightMode_Night`|Night mode is set to night|
|`MobileUtils_NightMode_Light`|Night mode is set to light|
|`MobileUtils_NightMode_Undefined`|Night mode is undefined|

<br>