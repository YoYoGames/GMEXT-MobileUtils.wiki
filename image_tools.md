<a id="top"></a>

# **Image Tools**

This module provides synchronous, on-disk image operations (reading dimensions, resizing and cropping) on **Android** and **iOS**.

The resize and crop functions overwrite the file at the given path. Because they run synchronously they are best used off the main gameplay path when working with large images.

## Functions

The following functions are provided to work with images:

* [mobile_utils_image_width](image_tools#mobile_utils_image_width)
* [mobile_utils_image_height](image_tools#mobile_utils_image_height)
* [mobile_utils_image_resize](image_tools#mobile_utils_image_resize)
* [mobile_utils_image_crop](image_tools#mobile_utils_image_crop)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_image_width

This function returns the width, in pixels, of the image at the given path.

The image is inspected on disk without being fully loaded into memory.

<br>

**Syntax:**

> ```gml
> mobile_utils_image_width(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the image file|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The image width in pixels, or `-1` if the file could not be read

<br>

**Example:**

```gml
var _w = mobile_utils_image_width(path);
if (_w == -1) show_debug_message("Could not read image");
```
The code above reads the width of an image and checks for the failure value.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_image_height

This function returns the height, in pixels, of the image at the given path.

The image is inspected on disk without being fully loaded into memory.

<br>

**Syntax:**

> ```gml
> mobile_utils_image_height(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the image file|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

The image height in pixels, or `-1` if the file could not be read

<br>

**Example:**

```gml
var _h = mobile_utils_image_height(path);
```
The code above reads the height of an image.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_image_resize

This function resizes the image at the given path to the requested pixel dimensions, overwriting the file in place.

The output format is chosen from the file extension: a `.jpg`/`.jpeg` path is written as JPEG, any other extension as PNG. The image is written to a temporary file and then moved over the original, so a failed encode does not destroy the source file.

> [!WARNING]
>
>  This function runs synchronously on the calling thread. Resizing a multi-megapixel image can block for a noticeable amount of time; avoid calling it every frame.

<br>

**Syntax:**

> ```gml
> mobile_utils_image_resize(path, width, height)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the image file to resize (overwritten in place)|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The target width in pixels (must be greater than 0)|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The target height in pixels (must be greater than 0)|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the image was resized and saved, `false` on invalid dimensions or a read/write failure

<br>

**Example:**

```gml
if (mobile_utils_image_resize(path, 256, 256))
{
    show_debug_message("Resized");
}
```
The code above resizes an image to 256x256 pixels in place.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_image_crop

This function crops the image at the given path to a rectangle, overwriting the file in place.

The crop rectangle is defined by its size (`width` x `height`) and its top-left origin (`offset_x`, `offset_y`), all in pixels. The rectangle must lie fully within the source image. As with [mobile_utils_image_resize](image_tools#mobile_utils_image_resize), the output format follows the file extension and the write is performed via a temporary file.

> [!WARNING]
>
>  This function runs synchronously on the calling thread and can block on large images.

<br>

**Syntax:**

> ```gml
> mobile_utils_image_crop(path, width, height, offset_x, offset_y)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the image file to crop (overwritten in place)|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The width of the crop rectangle in pixels (must be greater than 0)|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The height of the crop rectangle in pixels (must be greater than 0)|
|offset_x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The x coordinate of the crop rectangle's top-left corner, in pixels|
|offset_y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The y coordinate of the crop rectangle's top-left corner, in pixels|

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if the image was cropped and saved, `false` on an out-of-bounds rectangle or a read/write failure

<br>

**Example:**

```gml
// Crop the image to a centered square, then scale it down.
var _w = mobile_utils_image_width(path);
var _h = mobile_utils_image_height(path);
if (_w > _h) mobile_utils_image_crop(path, _h, _h, (_w - _h) / 2, 0);
else         mobile_utils_image_crop(path, _w, _w, 0, (_h - _w) / 2);
mobile_utils_image_resize(path, 300, 300);
```
The code above crops an image to a centered square and resizes it to 300x300 pixels.

<br>


---
