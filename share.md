<a id="top"></a>

# **Share**

This module provides interaction with images on the device.

## Functions

These are the functions in this module:

* [MobileUtils_Share_Open](share#mobileutils_share_open)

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
> MobileUtils_Share_Open(title, mime, path)
> ```

|Argument|Type|Description|
|----|----|----|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Title of the share (not available for all the providers)|
|mime|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|One of the following strings: `"text/plain"`, `"text/rtf"`, `"text/html"`, `"text/json"`, `"image/jpg"`, `"image/gif"`, `"application/pdf"`, `"*/*"`|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the file|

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