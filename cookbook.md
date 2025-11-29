## Android Security Cookbook

## Introduction

I am creating this document to give those without experience with Android internals and specific tooling though have at least a basic cyber security and computing knowledgebase a breif overview of the Android operating system, the Android Framework, system utilities, helpful tools, and security features of the OS. It is important to note that we assume you have at least a basic understanding of using the Linux shell and basic commands in addition to basic programming constructs.

## History of the Android Platform

Before continuing into the technical aspects I thought it might be helpful to explore how the platform started and how it has evolved into what we have today. Android is a free open source operating system based on the Linux Kernel developed by the Open Handset Alliance (which is lead by Google) with the version version being released in 2008. With the first Android device the T-Mobile G1 releasing shortly there after. Android versions (up until Android 10) were given code names based on desserts such as "Petit Four", "Cupcake", "Donut", and "Eclair". The UI also changed drastically Android 3.0 brought us Holo and Android 5 brought us Material design you can learn more about the evolution of the Android UI in an interesting YouTube video linked below

| Codename           | Version       | API level/NDK release |
| ------------------ | ------------- | --------------------- |
| Android16          | 16            | API level 36          |
| Android15          | 15            | API level 35          |
| Android14          | 14            | API level 34          |
| Android13          | 13            | API level 33          |
| Android12L         | 12            | API level 32          |
| Android12          | 12            | API level 31          |
| Android11          | 11            | API level 30          |
| Android10          | 10            | API level 29          |
| Pie                | 9             | API level 28          |
| Oreo               | 8.1.0         | API level 27          |
| Oreo               | 8.0.0         | API level 26          |
| Nougat             | 7.1           | API level 25          |
| Nougat             | 7.0           | API level 24          |
| Marshmallow        | 6.0           | API level 23          |
| Lollipop           | 5.1           | API level 22          |
| Lollipop           | 5.0           | API level 21          |
| KitKat             | 4.4 - 4.4.4   | API level 19          |
| Jelly Bean         | 4.3.x         | API level 18          |
| Jelly Bean         | 4.2.x         | API level 17          |
| Jelly Bean         | 4.1.x         | API level 16          |
| Ice Cream Sandwich | 4.0.3 - 4.0.4 | API level 15, NDK 8   |
| Ice Cream Sandwich | 4.0.1 - 4.0.2 | API level 14, NDK 7   |
| Honeycomb          | 3.2.x         | API level 13          |
| Honeycomb          | 3.1           | API level 12, NDK 6   |
| Honeycomb          | 3.0           | API level 11          |
| Gingerbread        | 2.3.3 - 2.3.7 | API level 10          |
| Gingerbread        | 2.3 - 2.3.2   | API level 9, NDK 5    |
| Froyo              | 2.2.x         | API level 8, NDK 4    |
| Eclair             | 2.1           | API level 7, NDK 3    |
| Eclair             | 2.0.1         | API level 6           |
| Eclair             | 2.0           | API level 5           |
| Donut              | 1.6           | API level 4, NDK 2    |
| Cupcake            | 1.5           | API level 3, NDK 1    |
| (no codename)      | 1.1           | API level 2           |
| (no codename)      | 1.0           | API level 1           |

Then the year 2009 brought Nexus One which was the first of the Nexus series of phones (Later rebraded into Pixels). The Nexus series were the first to get the latest security and feature updates released and were famous for their fast " bloat free" experience. This also saw the launch of "Google Play Edition" devices which were the latest flagships from the likes of Samsung, HTC, and Motorola running a more "stock" version of Android rather than that particular OEMs skin. Hopefully you enjoyed the mini history lesson now we can move on to the main content.

## Interacting with an Android Device via the command line

While Android was designed to be interacted with via touch, there is a debugging interface known as Android Debug Bridge (adb), which allows the user to interact with a device over USB or in later versions over WiFi or Bluetooth. Getting started with adb is very easy. Visit [this page](https://developer.android.com/tools/releases/platform-tools) and download the latest of sdk platform tools. Some Linux distributions might also package platform tools so it can be installed directly. Check your distribution's software repositories for more information. To enable the ADB interface, open Settings --> About Phone (on some devices, About might be under System) --> then tap the build number 7 times until you see a toast that says "You are now a Developer" (Who knew I could skip college and just tap a menu option 7 times). Once enabled, go to Settings --> System --> Developer Options and enable USB Debugging. Then use a high-quality data cable to connect your device to your PC. Once connected, run the command adb devices and your device should show up like below.

```css
adb devices
List of devices attached
 4df798d76f98cf6d        device
```

If it says unauthorized, then make sure to allow access by tapping "Allow".
![](https://ftc-docs.firstinspires.org/en/latest/_images/AllowUSBDebugging.jpg)

One of the most common things people do is install an apk file which can be done using the `adb install` command.

```css
adb install filename.apk
121 KB/s (10266176 bytes in 82.711s)
pkg: /data/local/tmp/filename.apk
Success
```

Another common command that is used is `adb push` and `adb pull`. They are used to push a file to the device or pull a file from the device. For example, to push example.apk to the sdcard run `adb push sdcard /sdcard` note that as discussed later, sdcard refers to internal storage regardless of if the device actually has a physical sdcard mounted. To use `adb pull` specify the

Now we will show the use of a shell. To start a shell session type `adb shell` and you will be dropped into a shell on the device. We will now go over the most commonly used commands.

#### am

The am command is used to manage activities that are running on a device. Think of an activity as a specific part of an application, like the login screen. The am command can be used to be used top start a specific activity or "view". It can also be used to start or stop services. These are not traditional Linux-style services as they are restricted to a sandbox and, unless the system is rooted and granted root permission, do not have access to modify the root file system.

```css
am start -a android.intent.action.VIEW
```

#### pm

pm is the package manager command on the Android operating system. pm is used to query users and packages on a system. For example `pm list packages` can be used to get a list of all applications installed on the system. `pm list users` can be used to get a list of all user profiles that are installed on the system. pm can also be used to install or uninstall packages given that the user executing the command has permissions to (un)install packages. pm is a very powerful utility and you should reference the full documentation command to learn about all of its options and features.

#### dpm

DPM, or Device Policy Manager is used to manage device admin apps and the active device admin. The most common dpm command is `dpm set-device-owner` which is used to specify which app is the device owner this is usually a companies EMM or MDM solution.

#### screencap

This command is used to take a screenshot of what is currently on the screen, assuming that this function is not disabled by device policy.

#### settings

The settings command can be used to configure settings on the device. Common namespaces include global, system, and secure. The key refers to the settings table for the value you are trying to configure. The settings tables are located under `/data/system/users/0/`. The value is the value that you are trying to change the setting to.

```css
adb shell settings put [namespace] [key] [value]
```

#### logcat

logcat is used to read the logs as they occur on the device. logcat is often used in conjunction with grep in order to search for specific events related to specific apps or services.

#### getprop/setprop

getprop/setprop are used in order to set build.prop values on the device. build.prop values are set at compile time of an Android ROM and are used to configure its features such as if on screen navigation keys are used.

### Unlocking the Bootloader

In order to gain root access or install a custom ROM, the bootloader must first be unlocked. Some devices or carriers don't support unlocking the bootloader. A helpful resource to see if your device can be unlocked is the bootloader unlock [wall of shame](https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame). For the purposes of this cookbook, we will be showing the unlock process for Pixel and Nexus devices. This process is usually fairly similar across device manufacturers. A word of warning for some devices, unlocking the bootloader will void your warranty and make you ineligible for support so do your research before unlocking. Also, anything you do in regards to flashing a custom ROM or rooting your device could cause a permanent brick. Bricking refers to making the device unusable. There are two types of bricks: hard bricks, and soft bricks. A hard brick is the type you want to avoid at all costs. These are usually not recoverable. A soft brick is a type of brick that can be fixed by reflashing software onto the device; sometimes this requires opening the device. Enough of that, let's get unlocking.

To start, open the Developer Options menu as described above and enable both USB Debugging and OEM Unlocking. If the OEM Unlocking setting is greyed out or not visible, then check the Bootloader wall of shame and XDA Forums to confirm your device can be unlocked. Enabling OEM Unlocking may trigger a factory reset so back up any data before continuing. Once unlocked, either set up the device and enable adb and run `adb reboot bootloader` or hold down a specific key combination such as Power and Volume Up. Once in the bootloader, run `fastboot devices` and confirm your device shows up.

```css
fastboot devices
 4df798d76f98cf6d        fastboot
```

If it shows up then run `fastboot flashing unlock` or `fastboot oem unlock` This depends on your device and Android version. Once you run the commad you will see a confirmation dialog like the one below. Just folliw the instructions on screen to unlock usually using the volume buttons to select an option using power to confirm.
![](https://source.android.com/static/docs/security/images/unlock-confirmation.png)

Once unlocked, you can now flash partitions on the system. For example, to flash a Magisk boot image.

```css
fastboot flash boot boot.img
Sending ‘boot_a’ (98304 KB) OKAY [ 2.118s]
Writing ‘boot_a’ OKAY [ 0.180s]
Finished. Total time: 2.380s
```

Remember when flashing your device, always take extreme care, as any mistakes could lead to a brick.

Another helpful command is `fastboot getvar all` which gets all variables associated with fastboot, such as the ability for the bootloader to be unlocked. The usefulness of this command varies by device

In addition to flashing partitions, we can erase partitions with `fastboot erase`.

## Introduction to Android Partition Layouts

While Android is based on Linux, the partitions are set up in a slightly different way. Below is a description of the most common partitions and what is stored in them.

`boot` The boot partition contains the ramdisk, which contains the system kernel. On Android 12 or newer, it contains a generic ramdisk and kernel.

`system` The system partition contains key system components such as libraries, SystemUI, system apps, the framework, and the root file system.

`system_ext` This partition contains extra system resources and proprietary modules that are used by the system.

`product` The product partition contains product-specific modules that are not bundled with another partition.

`vendor` The vendor partition contains vendor specific modules required for the system.

`recovery` The recovery partition contains the Android recovery which is used to recover the device as well as to apply over the air updates.

`vbmeta` This partition stores information related to Android Verified Boot.

`cache` Contains temporary data that is used during updates.

`userdata` This partition stores app and user data including customization data.

There is also another layout called A/B partitions, however that is out of scope of this cookbook and you can learn more about it in the resouces section.

## Android Verified Boot

Verified boot was created to ensure that all code that executes on a device comes from a trusted source. It takes a multilayered approach by establishing a chain of trust starting from hardware-protected root of trust to the bootloader to the boot partition and other verified partitions including system, vendor, and optionally oem partitions. Android Verified Boot also has anti rollback protection checking to make sure the correct version of Android is present. In addition to verification of the OS it also shows its state to the user.

![](https://source.android.com/static/docs/security/images/verified-boot-flow.png)

#### Device state

Whenever the device is powered on the device checks its unlocked state to see if it is `LOCKED` or `UNLOCKED`. The user can have confidence that the device has not been verified as long as there is no warning.

* YELLOW: Warning screen for LOCKED devices with custom root of trust set
* ORANGE: Warning screen for UNLOCKED devices
* RED (eio): Warning screen for dm-verity corruption
* RED (no os found): No valid OS found

Show a YELLOW screen on every boot if the device is LOCKED, a custom root of trust has been set, and the image was signed with this custom root of trust

Show an ORANGE screen on every boot if the device is UNLOCKED.

Show a RED `eio` screen if a valid version of Android is found and the device is currently in the `eio` dm-verity mode.

Show a RED screen is shown if no valid version of Android can be found. The device can't continue booting.

## Next Steps

* Read the source [https://source.android.com](https://source.android.com)
* Buy a development board YY3568, Mediatek X20, and Raspberry Pi are great choices!
* Explore vendor-specific flash tools such as SP Flash Tools, ODIN, Livesuit, QFIL, xflash, and RKDeveloptool
* Buy an Android Device, Pixel and Nexus devices are great! Make sure you check the bootloader unlock [wall of shame](https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame) before purchasing!
* Buy an old device to flash a custom ROM. There is a great community on XDA Forums regarding this subject.

## Resources

* [Eras of Android UI](https://youtu.be/KCOpaffT4xI?si=J0yD99mGXOps9pkg)
* [History of Android at #GoogleIO](https://www.youtube.com/watch?v=wcrB7Ho5UaM)
* [The History of Android - Versions, Features and Origins](https://www.youtube.com/watch?v=ChkZkYIePfY)
* [What is a Google Phone!?! Reviewing Every Pixel/Nexus Ever!](https://www.youtube.com/watch?v=7nM6EaR50Tc)
* [Google I/O 2014 Keynote](https://www.youtube.com/watch?v=biSpvXBGpE0)
* [https://twrp.me](https://twrp.me)
* [https://source.android.com/docs/core/architecture/bootloader/locking\_unlocking](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking)
* [https://su.chainfire.eu/](https://su.chainfire.eu/)
* [https://github.com/topjohnwu/Magisk](https://github.com/topjohnwu/Magisk)
* [https://developer.android.com/tools/adb](https://developer.android.com/tools/adb)
* [https://source.android.com/docs/core/ota/dynamic\_partitions/implement](https://source.android.com/docs/core/ota/dynamic_partitions/implement)
* [https://source.android.com/docs/core/architecture/partitions#soong-product-variants](https://source.android.com/docs/core/architecture/partitions#soong-product-variants)
* [https://source.android.com/docs/security/features/verifiedboot](https://source.android.com/docs/security/features/verifiedboot)
