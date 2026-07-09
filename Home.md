<a id="top"></a>

# **Mobile Utils**



## Extension's Features

* Take a photo with the device camera and pick an image from the gallery
* Resize and crop images on disk
* Present the native share sheet for text and files
* Open the application's system settings page
* Query the device's light/dark (night) mode
* Trigger predefined and custom device vibrations / haptics
* Schedule, cancel and listen for local notifications
* Register for Apple Push Notifications (APNs) and read the device token
* Request and query the microphone (audio recording) permission


## Introduction

Mobile Utils is a set of helpers offering various device functionality on the mobile platforms **Android** and **iOS**. It is assembled from several small, independent sub-extensions so that a project only pulls in the features (and the associated permissions) that it actually uses.

> [!NOTE]
>
>  To avoid injecting unnecessary permissions into your application's manifest, the functionality is split into distinct modules. Import only the modules your game needs — each one is documented separately below.

The asynchronous functions (for example [mobile_utils_camera_open](camera#mobile_utils_camera_open) or [mobile_utils_share_open](share#mobile_utils_share_open)) do not return their result immediately; instead they take a `callback` method that is invoked once the operation finishes. See the [Getting Started](getting_started) guide for how to work with these callbacks, and [Extension Options](extension_options) for the per-module setup values.


## Guides

The following guides help you set up and start using the extension:

* [Getting Started](getting_started)
* [Extension Options](extension_options)

## Modules

The following modules are available under the Mobile Utils extension:

* [Camera](camera)
* [Gallery](gallery)
* [Image Tools](image_tools)
* [Share](share)
* [Settings](settings)
* [Night Mode](nightmode)
* [Device Vibration](vibration)
* [Local Notifications](local_notifications)
* [Push Notifications (APNs)](apn)
* [Microphone](microphone)

<br>

---
