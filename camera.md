<a id="top"></a>

# **Camera**

This module provides interaction with the device's camera on **Android** and **iOS**.

## Functions

The following function is provided to work with the camera:

* [mobile_utils_camera_open](camera#mobile_utils_camera_open)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_camera_open

This function brings up the device camera so the player can take a photo.

This is an asynchronous function: it does not return the captured image directly. Instead, once the player takes a photo (or cancels), the `callback` method is invoked with the outcome. On success the photo is written to a file in the application's storage area and its absolute path is passed to the callback.

> [!NOTE]
>
>  On iOS the camera permission is requested automatically the first time the camera is opened; the prompt text comes from the Camera Usage Description extension option (see [Extension Options](extension_options)). On Android the capture is delegated to the system camera app, so no `CAMERA` permission is required.
> [!WARNING]
>
>  On Android the captured image is the camera app's thumbnail bitmap (reduced resolution) and is saved as a PNG, whereas iOS saves a full JPEG. Account for this difference when displaying or uploading the result.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> mobile_utils_camera_open(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The method to call once the capture attempt finishes|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when the capture attempt finishes.

|Key|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether a photo was captured and saved|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The absolute path to the saved image (empty when `success` is `false`)|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message (empty when `success` is `true`; e.g. the capture was cancelled)|

<br>

**Example:**

```gml
mobile_utils_camera_open(function(_success, _path, _error)
{
    if (!_success)
    {
        show_debug_message("Camera failed: " + _error);
        return;
    }
    sprite = sprite_add(_path, 1, false, false, 0, 0);
});
```
The code above opens the camera and, when a photo is taken, loads the saved image into a sprite.

<br>


---
