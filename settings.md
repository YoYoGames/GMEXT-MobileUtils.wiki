<a id="top"></a>

# **Settings**

This module opens the application's system settings page on **Android** and **iOS**.

## Functions

The following function is provided:

* [mobile_utils_app_popup_settings_show](settings#mobile_utils_app_popup_settings_show)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_app_popup_settings_show

This function opens the operating system's Settings page for your application.

This is useful for directing the player to the system settings when a permission they previously denied needs to be granted manually (the app cannot change those settings itself).

This is an asynchronous function: the `callback` method reports whether the operating system accepted the request to open the settings page.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> mobile_utils_app_popup_settings_show(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The method to call once the request to open the settings page has been made|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when the request to open the application settings page has been made.

|Key|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the operating system accepted the request to open the settings page|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message (empty when `success` is `true`)|

<br>

**Example:**

```gml
mobile_utils_app_popup_settings_show(function(_success, _error)
{
    if (_success) show_debug_message("Application settings opened.");
    else show_debug_message("Could not open settings: " + _error);
});
```
The code above opens this application's system settings page and logs the outcome.

<br>


---
