<a id="top"></a>

# **Share**

This module presents the native share sheet for sharing text and files on **Android** and **iOS**.

## Functions

The following function is provided to share content:

* [mobile_utils_share_open](share#mobile_utils_share_open)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# mobile_utils_share_open

This function presents the native share sheet so the player can share text or a file with another application.

The `mime` argument selects what is shared. For a text MIME type (`text/plain`, `text/rtf`, `text/html`, `text/json` or `application/json`) the `value` is the text to share. For any other MIME type the `value` is a filename resolved relative to the application's storage area, and that file is shared. An empty `mime` defaults to `*/*` on Android.

> [!NOTE]
>
>  The `success` reported to the callback means the share sheet was successfully presented — it does not indicate whether the player actually completed a share, which the operating system does not report back.
> [!NOTE]
>
>  To share a file it must first exist inside the application's storage. A typical pattern is to `file_copy` an included file into the sandbox and pass that filename as `value`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> mobile_utils_share_open(title, mime, value, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The title shown on the share chooser|
|mime|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The MIME type of the content being shared (e.g. `"text/plain"`, `"image/jpeg"`, `"application/pdf"`)|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The text to share (text MIME types) or the filename to share (other MIME types)|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The method to call once the share sheet has been presented|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback is triggered when the share sheet has been presented (or failed to present).

|Key|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the share sheet was successfully presented|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message (empty when `success` is `true`)|

<br>

**Example:**

```gml
// Share a line of text.
mobile_utils_share_open("Title!", "text/plain", "Hello World", function(_success, _error)
{
    if (!_success) show_debug_message("Share failed: " + _error);
});

// Share an image file (copied into the sandbox first).
var _file = "shared_image.jpg";
file_copy("YYImage.jpg", _file);
mobile_utils_share_open("Title!", "image/jpeg", _file, function(_success, _error) {});
```
The code above shares a text string and, separately, an image file through the native share sheet.

<br>


---
