<a id="top"></a>

# **Device Vibration**

This module contains functions to interact with device vibration.

## Android Functions

The following functions can be used on Android:

* [MobileUtils_Android_Vibrate_Shot](vibration#mobileutils_android_vibrate_shot)
* [MobileUtils_Android_Vibrate_Predefined](vibration#mobileutils_android_vibrate_predefined)
* [MobileUtils_Android_Vibrate_Available](vibration#mobileutils_android_vibrate_available)

## Taptic Engine (iOS)

The following functions can be used on iOS:

* [MobileUtils_TapticEngine_Is_Supported](vibration#mobileutils_tapticengine_is_supported)
* [MobileUtils_TapticEngine_Vibrate](vibration#mobileutils_tapticengine_vibrate)

## Web Vibrate (HTML5)

The following functions can be used on web:

* [MobileUtils_Web_Vibrate_Available](vibration#mobileutils_web_vibrate_available)
* [MobileUtils_Web_Vibrate_Shot](vibration#mobileutils_web_vibrate_shot)

## Constants

These are the constants that you can use:

* [MobileUtils_Android_Vibrate_EFFECT](vibration#mobileutils_android_vibrate_effect)
* [TAPTIC_ENGINE_KIND](vibration#taptic_engine_kind)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Android_Vibrate_Shot

This function creates a one-shot vibration.

A one-shot vibration will vibrate constantly for the specified period of time at the specified amplitude, and then stop.

<br>

**Syntax:**

> ```gml
> MobileUtils_Android_Vibrate_Shot(milliseconds, amplitude)
> ```

|Argument|Type|Description|
|----|----|----|
|milliseconds|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of milliseconds to vibrate|
|amplitude|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The amplitude of the vibration. This is a value between 1 and 255, or -1 for the default|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
if (os_type != os_android) { exit; }

var _perm_vibrate = "android.permission.VIBRATE";
if (os_check_permission(_perm_vibrate))
{
    MobileUtils_Android_Vibrate_Shot(1000, 255);
} else
{
    os_request_permission(_perm_vibrate);
}
```
The code example above first checks if the [os_type](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/OS_And_Compiler/os_type.htm) is `os_android` and if it's not, exits the block of code.
It then checks if the permission `"android.permission.VIBRATE"` is granted. If it is, a one-shot vibration of 1 second is created, with a maximal amplitude of 255.
If the permission hasn't been granted, it is requested with a call to [os_request_permission](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/OS_And_Compiler/os_request_permission.htm).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Android_Vibrate_Predefined

This function creates a predefined vibration effect.

<br>

**Syntax:**

> ```gml
> MobileUtils_Android_Vibrate_Predefined(effectId)
> ```

|Argument|Type|Description|
|----|----|----|
|effectId|[MobileUtils_Android_Vibrate_EFFECT](vibration#mobileutils_android_vibrate_effect)|The predefined effect to create|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
if (os_type != os_android) { exit; }

var _perm_vibrate = "android.permission.VIBRATE";
if (os_check_permission(_perm_vibrate))
{
    MobileUtils_Android_Vibrate_Predefined(MobileUtils_Android_Vibrate_EFFECT_HEAVY_CLICK);
} else
{
    os_request_permission(_perm_vibrate);
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Android_Vibrate_Available

This function returns if device vibration is available.

<br>

**Syntax:**

> ```gml
> MobileUtils_Android_Vibrate_Available()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
if (MobileUtils_Android_Vibrate_Available())
{
    show_debug_message("This device supports vibration.");
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_TapticEngine_Is_Supported

This function returns whether Taptic Engine is supported.

<br>

**Syntax:**

> ```gml
> MobileUtils_TapticEngine_Is_Supported()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_TapticEngine_Vibrate

This function vibrates the device using Taptic Engine.

<br>

**Syntax:**

> ```gml
> MobileUtils_TapticEngine_Vibrate(kind)
> ```

|Argument|Type|Description|
|----|----|----|
|kind|[TAPTIC_ENGINE_KIND](vibration#taptic_engine_kind)|The kind of effect to create|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Web_Vibrate_Available

This function returns whether web vibrate is available.

<br>

**Syntax:**

> ```gml
> MobileUtils_Web_Vibrate_Available()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if MobileUtils_Web_Vibrate_Available()
{
    MobileUtils_Web_Vibrate_Shot(400);
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Web_Vibrate_Shot

This function vibrates the device for a given number of milliseconds.

<br>

**Syntax:**

> ```gml
> MobileUtils_Web_Vibrate_Shot()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
if MobileUtils_Web_Vibrate_Available()
{
    MobileUtils_Web_Vibrate_Shot(400);
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Android_Vibrate_EFFECT

This set of constants represents the predefined vibration effects that can be used.

These constants are referenced by the following functions:

* [MobileUtils_Android_Vibrate_Predefined](vibration#mobileutils_android_vibrate_predefined)

<br>

|Member|Description|
|----|----|
|`MobileUtils_Android_Vibrate_EFFECT_CLICK`|A click effect.|
|`MobileUtils_Android_Vibrate_EFFECT_DOUBLE_CLICK`|A double click effect.|
|`MobileUtils_Android_Vibrate_EFFECT_HEAVY_CLICK`|A heavy click effect.|
|`MobileUtils_Android_Vibrate_EFFECT_TICK`|A tick effect.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# TAPTIC_ENGINE_KIND

This set of constants represents the predefined vibration effects to be used with Taptic Engine.

These constants are referenced by the following functions:

* [MobileUtils_TapticEngine_Vibrate](vibration#mobileutils_tapticengine_vibrate)

<br>

|Member|Description|
|----|----|
|`TAPTIC_ENGINE_IMPACT_LIGHT`||
|`TAPTIC_ENGINE_IMPACT_MEDIUM`||
|`TAPTIC_ENGINE_IMPACT_HEAVY`||
|`TAPTIC_ENGINE_IMPACT_RIGID`||
|`TAPTIC_ENGINE_IMPACT_SOFT`||
|`TAPTIC_ENGINE_SELECTION`||
|`TAPTIC_ENGINE_NOTIFICATION_WARNING`||
|`TAPTIC_ENGINE_NOTIFICATION_SUCCESS`||
|`TAPTIC_ENGINE_NOTIFICATION_ERROR`||

<br>