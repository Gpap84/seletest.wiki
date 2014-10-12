# _**Appium server setup**_

## Android tools

* Download Android SDK from [Android SDK downloads](https://developer.android.com/sdk/installing/index.html)<br>
* Set ANDROID_HOME pointing to folder where sdk is downloaded<br>
* Set ADB_HOME to point to platform-tools under sdk download folder<br>
* Download Appium from [Appium download link](http://appium.io/)

Running tests on emulators:

* Create one emulator executing AVD Manager.exe under SDK download.
* In order to find out the appPackage and appActivity for the .apk under test go to build_tools under SDK folder and execute `aapt dump badging "path to .apk"`

![appdetails](https://cloud.githubusercontent.com/assets/3785668/4515207/5edd8b56-4bb0-11e4-8809-5826081b37d0.png)

## Inspect Mobile Elements using uiAutomator


