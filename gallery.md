<a id="top"></a>

# **Gallery**

This module lets the player pick an image from the device's photo gallery on **Android** and **iOS**.

## Functions

The following function is provided to work with the gallery:

* [mobile_utils_gallery_open](gallery#mobile_utils_gallery_open)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_gallery_open

This function opens the device's photo gallery so the player can pick an image.

This is an asynchronous function: once the player selects an image (or cancels), the `callback` method is invoked with the outcome. On success the chosen image is copied into the application's storage area and both its absolute path and its base filename are passed to the callback.

> [!NOTE]
>
>  On iOS the photo-library permission is requested automatically; the prompt text comes from the Photo Usage Description extension option (see [Extension Options](extension_options)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> mobile_utils_gallery_open(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The method to call once the selection finishes|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when the gallery selection finishes.

|Key|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether an image was selected and copied|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The absolute path to the copied image (empty when `success` is `false`)|
|filename|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The base filename of the selected image (empty when `success` is `false`)|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message (empty when `success` is `true`; e.g. the selection was cancelled)|

<br>

**Example:**

```gml
mobile_utils_gallery_open(function(_success, _path, _filename, _error)
{
    if (!_success)
    {
        show_debug_message("Gallery failed: " + _error);
        return;
    }
    show_debug_message($"Selected {_filename}");
    sprite = sprite_add(_path, 1, false, false, 0, 0);
    if (file_exists(_path)) file_delete(_path);
});
```
The code above lets the player pick an image, loads it into a sprite and then removes the temporary copy.

<br>


---
