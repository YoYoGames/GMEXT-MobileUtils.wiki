<a id="top"></a>

# **Gallery**

This module provides interaction with the gallery.

## Functions

These are the functions in this module:

* [MobileUtils_Gallery_Open](gallery#mobileutils_gallery_open)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Gallery_Open

This function opens the gallery to select a photo.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> MobileUtils_Gallery_Open()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"MobileUtils_Gallery_Open"`|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the image|

<br>

**Example:**

```gml
MobileUtils_Gallery_Open();
```
The code sample above triggers the mobile device gallery overlay, allowing the user to select a photo, this will later trigger a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if(async_load[?"type"] == "MobileUtils_Gallery_Open")
{
    var _path = async_load[?"path"];
    MobileUtils_Image_Resize(_path, 300, 300);
    MobileUtils_Image_Crop(_path, 100, 100, 100, 100);
    Obj_MobileUtils_Gallery_Picture.sprite = sprite_add(_path, 0, 0, 0, 0, 0);
}
```
The code above matches the response against the correct event **type** and proceeds to resize, crop and load the sprite into a variable.

<br>

<br>