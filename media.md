<a id="top"></a>

# **Mobile Media**

This module allows **Android** and **iOS** developers to interact with the camera and gallery applications of the mobile device.

> [!NOTE]
>
>  In order to avoid injecting unnecessary permissions into the application manifest this module is separated into four distinct modules depending on your game requirements.

## Camera Functions

These functions are provided to work with the camera.

* [MobileUtils_Camera_Open](media#mobileutils_camera_open)

## Gallery Functions

These functions are provided to work with the gallery.

* [MobileUtils_Gallery_Open](media#mobileutils_gallery_open)

## Image Tools Functions

These functions are provided to work with images and edit them.

* [MobileUtils_Image_Width](media#mobileutils_image_width)
* [MobileUtils_Image_Height](media#mobileutils_image_height)
* [MobileUtils_Image_Resize](media#mobileutils_image_resize)
* [MobileUtils_Image_Crop](media#mobileutils_image_crop)

## Share Functions

These functions are provided to share files.

* [MobileUtils_Share_Open](media#mobileutils_share_open)

## Settings Functions

These functions are provided to interact with settings.

* [MobileUtils_AppPopupSettings_Show](media#mobileutils_apppopupsettings_show)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Camera_Open

This function brings up the camera to take a picture.

> [!NOTE]
>
>  On iOS devices, permissions will be requested automatically. Android developers already have the required permissions added to the manifest by the extension:  `android.permission.READ_EXTERNAL_STORAGE`, `android.permission.WRITE_EXTERNAL_STORAGE`, `android.permission.CAMERA`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> MobileUtils_Camera_Open()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"MobileUtils_Camera_Open"`|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the photo|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether a picture was taken|

<br>

**Example:**

```gml
var _read = "android.permission.READ_EXTERNAL_STORAGE";
var _write = "android.permission.WRITE_EXTERNAL_STORAGE";
var _camera = "android.permission.CAMERA";

if(os_type == os_ios or os_check_permission(_write) and os_check_permission(_read) and os_check_permission(_camera))
{
    MobileUtils_Camera_Open();
}
else
{
    if(!os_check_permission(_write) and !os_check_permission(_read))
        os_request_permission(_write, _read);

    if(!os_check_permission(_camera))
        os_request_permission(_camera);
}
```
The code sample above triggers the mobile device camera overlay that will allow users to take a photo. This photo path can be later caught inside a [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

```gml
if(async_load[?"type"] == "MobileUtils_Camera_Open")
{
    var _path = async_load[?"path"];
    Obj_MobileUtils_Camera_Picture.sprite = sprite_add(_path, 0, 0, 0, 0, 0);
}
```
The code above matches the response against the correct event **type** and loads the newly taken photo.

<br>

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
The code above was extracted from the [MobileUtils_Gallery_Open](media#mobileutils_gallery_open) sample and shows an example on how to crop an image (for a complete example please refer to the respective function).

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
The code above was extracted from the [MobileUtils_Gallery_Open](media#mobileutils_gallery_open) sample and shows an example on how to get the height of an image (for a complete example please refer to the respective function).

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
The code above was extracted from the [MobileUtils_Gallery_Open](media#mobileutils_gallery_open) sample and shows an example on how to resize an image (for a complete example please refer to the respective function).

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
The code above was extracted from the [MobileUtils_Gallery_Open](media#mobileutils_gallery_open) sample and shows an example on how to get the width of an image (for a complete example please refer to the respective function).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_Share_Open

This function brings up a share popup.

> [!NOTE]
>
>  On iOS devices, permissions will be requested automatically. Android developers already have the required permissions added to the manifest by the extension: `android.permission.READ_EXTERNAL_STORAGE`, `android.permission.WRITE_EXTERNAL_STORAGE`, `android.permission.CAMERA`.

<br>

**Syntax:**

> ```gml
> MobileUtils_Share_Open(title, path, mime)
> ```

|Argument|Type|Description|
|----|----|----|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title of the share (not available for all the providers)|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the file|
|mime|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|One of the following strings: `"text/plain"`, `"text/rtf"`, `"text/html"`, `"text/json"`, `"image/jpg"`, `"image/gif"`, `"application/pdf"`, `"*/*"`|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
var _file = "mSharedImage.gif";
file_copy("YYImage.jpg", _file);

var _read = "android.permission.READ_EXTERNAL_STORAGE";
var _write = "android.permission.WRITE_EXTERNAL_STORAGE";
if(os_check_permission(_write) and os_check_permission(_read))
{
    MobileUtils_Share_Open("Title!", "image/jpg", _file);
}
else
{
    os_request_permission(_write, _read);
}

```
The above code shows a code example.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# MobileUtils_AppPopupSettings_Show

This function brings up the app settings.

<br>

**Syntax:**

> ```gml
> MobileUtils_AppPopupSettings_Show()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
MobileUtils_AppPopupSettings_Show();
```

<br>

<br>