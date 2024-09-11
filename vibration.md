<a id="top"></a>

# **Device Vibration**

This module contains functions to interact with device vibration on the Android, iOS and HTML5 platforms.

## Functions

The following functions can be used:

* [MobileUtils_Vibrate_Shot](vibration#mobileutils_vibrate_shot)
* [MobileUtils_Vibrate_Predefined](vibration#mobileutils_vibrate_predefined)
* [MobileUtils_Vibrate_Is_Available](vibration#mobileutils_vibrate_is_available)

## Constants

These are the constants that you can use:

* [MobileUtils_VIBRATE_KIND](vibration#mobileutils_vibrate_kind)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Vibrate_Shot

This function creates a one-shot vibration.

A one-shot vibration will vibrate constantly for the specified period of time at the specified amplitude, and then stop.

> [!NOTE]
>
>  On iOS versions < 13 this function's `milliseconds` parameter is ignored and it plays a medium impact predefined effect instead (`MobileUtils_VIBRATE_KIND_IOS_IMPACT_MEDIUM`).

<br>

**Syntax:**

> ```gml
> MobileUtils_Vibrate_Shot(milliseconds, amplitude)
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
if(MobileUtils_Vibrate_Is_Available())
{
    MobileUtils_Vibrate_Shot(1000);
}
```
The code example first checks if device vibration is available using [MobileUtils_Vibrate_Is_Available](vibration#mobileutils_vibrate_is_available). If it is, a one-shot vibration of one second is created using [MobileUtils_Vibrate_Shot](vibration#mobileutils_vibrate_shot).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Vibrate_Predefined

This function creates a predefined vibration effect.

> [!NOTE]
>
>  This function is unsupported on HTML5.

<br>

**Syntax:**

> ```gml
> MobileUtils_Vibrate_Predefined(effectId)
> ```

|Argument|Type|Description|
|----|----|----|
|effectId|[MobileUtils_VIBRATE_KIND](vibration#mobileutils_vibrate_kind)|The predefined effect to create|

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
    MobileUtils_Vibrate_Predefined(MobileUtils_VIBRATE_KIND_ANDROID_HEAVY_CLICK);
} else
{
    os_request_permission(_perm_vibrate);
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Vibrate_Is_Available

This function returns if device vibration is available.

The function returns 0 if vibration is not available, 1 if it is and 2 if extra functionality can be used.

<br>

**Syntax:**

> ```gml
> MobileUtils_Vibrate_Is_Available()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (MobileUtils_Vibrate_Is_Available())
{
    show_debug_message("This device supports vibration.");
}
```
The code example above checks if device vibration is available using [MobileUtils_Vibrate_Is_Available](vibration#mobileutils_vibrate_is_available) and shows a debug message if true.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_VIBRATE_KIND

This set of constants represents the predefined vibration effects that can be used.

> [!NOTE]
>
>  Constants are included for both Android and iOS. You should make sure to use the right constant on the right platform.

These constants are referenced by the following functions:

* [MobileUtils_Vibrate_Predefined](vibration#mobileutils_vibrate_predefined)

<br>

|Member|Description|
|----|----|
|`MobileUtils_VIBRATE_KIND_ANDROID_CLICK`|A click effect on Android.|
|`MobileUtils_VIBRATE_KIND_ANDROID_DOUBLE_CLICK`|A double click effect on Android.|
|`MobileUtils_VIBRATE_KIND_ANDROID_HEAVY_CLICK`|A heavy click effect on Android.|
|`MobileUtils_VIBRATE_KIND_ANDROID_TICK`|A tick effect on Android.|
|`MobileUtils_VIBRATE_KIND_IOS_IMPACT_LIGHT`|A light impact haptic effect on iOS.|
|`MobileUtils_VIBRATE_KIND_IOS_IMPACT_MEDIUM`|A medium impact haptic effect on iOS.|
|`MobileUtils_VIBRATE_KIND_IOS_IMPACT_HEAVY`|A heavy impact haptic effect on iOS.|
|`MobileUtils_VIBRATE_KIND_IOS_IMPACT_RIGID`|A rigid impact haptic effect on iOS. This is only available on iOS >= 13.|
|`MobileUtils_VIBRATE_KIND_IOS_IMPACT_SOFT`|A soft impact haptic effect on iOS. This is only available on iOS >= 13.|
|`MobileUtils_VIBRATE_KIND_IOS_SELECTION`|A selection haptic effect on iOS.|
|`MobileUtils_VIBRATE_KIND_IOS_NOTIFICATION_WARNING`|A warning notification haptic effect on iOS.|
|`MobileUtils_VIBRATE_KIND_IOS_NOTIFICATION_SUCCESS`|A success notification haptic effect on iOS.|
|`MobileUtils_VIBRATE_KIND_IOS_NOTIFICATION_ERROR`|An error notification haptic effect on iOS.|

<br>