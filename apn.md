<a id="top"></a>

# **Push Notifications (APNs)**

This module registers for Apple Push Notifications and exposes the device token. It is **iOS-only and experimental** — the functions do nothing on Android, so guard calls with `os_type == os_ios`.

## Functions

The following functions are provided to work with push notifications:

* [mobile_utils_apn_register](apn#mobile_utils_apn_register)
* [mobile_utils_apn_get_token](apn#mobile_utils_apn_get_token)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_apn_register

This function registers the device for Apple Push Notifications (APNs) and returns the resulting device token.

Registration requests notification authorization and then asks Apple for a device token. Once obtained the token is cached for the rest of the process, so subsequent calls return it immediately. Send the token to your push backend so it can address this device.

> [!NOTE]
>
>  This is an iOS-only, experimental feature. On Android the function is not implemented and does nothing; guard your call with `os_type == os_ios`. Set the APS Environment extension option to `production` for release builds (see [Extension Options](extension_options)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> mobile_utils_apn_register(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The method to call once registration finishes|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when APNs registration finishes.

|Key|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether a device token was obtained|
|token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The APNs device token as a hex string (empty when `success` is `false`)|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message (empty when `success` is `true`)|

<br>

**Example:**

```gml
if (os_type != os_ios) return;
mobile_utils_apn_register(function(_success, _token, _error)
{
    if (_success) show_debug_message("Device token: " + _token);
    else show_debug_message("APNs registration failed: " + _error);
});
```
The code above registers for push notifications on iOS and logs the device token.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_apn_get_token

This function returns the APNs device token obtained by [mobile_utils_apn_register](apn#mobile_utils_apn_register) earlier in this session.

> [!NOTE]
>
>  This is an iOS-only, experimental feature. It returns an empty string if registration has not completed (or on Android).

<br>

**Syntax:**

> ```gml
> mobile_utils_apn_get_token()
> ```

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

The cached APNs device token, or an empty string if none is available

<br>

**Example:**

```gml
var _token = mobile_utils_apn_get_token();
if (_token != "") show_debug_message("Token: " + _token);
```
The code above reads the cached push token and uses it if one is available.

<br>


---
