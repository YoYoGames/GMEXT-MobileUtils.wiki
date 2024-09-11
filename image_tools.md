<a id="top"></a>

# **Image Tools**

This module provides interaction with images on the device.

## Functions

These are the functions in this module:

* [MobileUtils_Image_Width](image_tools#mobileutils_image_width)
* [MobileUtils_Image_Height](image_tools#mobileutils_image_height)
* [MobileUtils_Image_Resize](image_tools#mobileutils_image_resize)
* [MobileUtils_Image_Crop](image_tools#mobileutils_image_crop)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Image_Crop

This function crops the image at the given file path to the given dimensions.

<br>

**Syntax:**

> ```gml
> MobileUtils_Image_Crop(path, w, h, x, y)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the image|
|w|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The width of the zone to crop|
|h|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The height of the zone to crop|
|x|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The x offset of the zone to crop|
|y|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The y offset of the zone to crop|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
if(async_load[?"type"] == "MobileUtils_Gallery_Open")
{
    var _path = async_load[?"path"];
    if(MobileUtils_Image_Width(_path) != 300 or MobileUtils_Image_Height(_path) != 300)
    {
        MobileUtils_Image_Resize(_path, 300, 300);
        MobileUtils_Image_Crop(_path, 100, 100, 100, 100);
        MobileUtils_Image_Resize(_path, 300, 300);
    }
    Obj_MobileUtils_Gallery_Picture.sprite = sprite_add(_path, 0, 0, 0, 0, 0);
}
```
The code above was extracted from the [MobileUtils_Gallery_Open](gallery#mobileutils_gallery_open) sample and shows an example on how to crop an image (for a complete example please refer to the respective function).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Image_Height

This function returns the height of an image.

<br>

**Syntax:**

> ```gml
> MobileUtils_Image_Height(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the image|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(async_load[?"type"] == "MobileUtils_Gallery_Open")
{
    var _path = async_load[?"path"];
    if(MobileUtils_Image_Width(_path) != 300 or MobileUtils_Image_Height(_path) != 300)
    {
        MobileUtils_Image_Resize(_path, 300, 300);
        MobileUtils_Image_Crop(_path, 100, 100, 100, 100);
        MobileUtils_Image_Resize(_path, 300, 300);
    }
    Obj_MobileUtils_Gallery_Picture.sprite = sprite_add(_path, 0, 0, 0, 0, 0);
}
```
The code above was extracted from the [MobileUtils_Gallery_Open](gallery#mobileutils_gallery_open) sample and shows an example on how to get the height of an image (for a complete example please refer to the respective function).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Image_Resize

This function resizes an image.

<br>

**Syntax:**

> ```gml
> MobileUtils_Image_Resize(path, width, height)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the image|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The width of the zone to crop|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The height of the zone to crop|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
if(async_load[?"type"] == "MobileUtils_Gallery_Open")
{
    var _path = async_load[?"path"];
    if(MobileUtils_Image_Width(_path) != 300 or MobileUtils_Image_Height(_path) != 300)
    {
        MobileUtils_Image_Resize(_path, 300, 300);
        MobileUtils_Image_Crop(_path, 100, 100, 100, 100);
        MobileUtils_Image_Resize(_path, 300, 300);
    }
    Obj_MobileUtils_Gallery_Picture.sprite = sprite_add(_path, 0, 0, 0, 0, 0);
}
```
The code above was extracted from the [MobileUtils_Gallery_Open](gallery#mobileutils_gallery_open) sample and shows an example on how to resize an image (for a complete example please refer to the respective function).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Image_Width

This function returns the width of an image.

<br>

**Syntax:**

> ```gml
> MobileUtils_Image_Width(path)
> ```

|Argument|Type|Description|
|----|----|----|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the image|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(async_load[?"type"] == "MobileUtils_Gallery_Open")
{
    var _path = async_load[?"path"];
    if(MobileUtils_Image_Width(_path) != 300 or MobileUtils_Image_Height(_path) != 300)
    {
        MobileUtils_Image_Resize(_path, 300, 300);
        MobileUtils_Image_Crop(_path, 100, 100, 100, 100);
        MobileUtils_Image_Resize(_path, 300, 300);
    }
    Obj_MobileUtils_Gallery_Picture.sprite = sprite_add(_path, 0, 0, 0, 0, 0);
}
```
The code above was extracted from the [MobileUtils_Gallery_Open](gallery#mobileutils_gallery_open) sample and shows an example on how to get the width of an image (for a complete example please refer to the respective function).

<br>

<br>