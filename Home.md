## Setting Up the Config
1. Open Notepad and add the following:
````xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<appSettings>
  <add key="deviceSerials" value="emulator-5554"/>
  <add key="path" value="C:\Xamarin\example.apk"/>
</appSettings>
</configuration>
````
1. Save as App.config and then drag and drop into your project
1. Select “Build” → “Rebuild Solution”
1. Select “Test” → “Windows” → “Test Explorer”
1. The test should have the Device ID from the App.config

## Running the Tests
You can use Visual Studio’s Test Explorer to execute tests.
1. Select “Tools” > “Android” > “Android Emulator Manager…”
1. Select the device you’d like to run on and then select “Start”
1. Select “Launch”
   1. If you have any errors reported, fix them and try again. I had to disable HyperVisor and reboot.
1. Wait until the emulated device is fully booted up
1. In “Test Explorer”, right-click your test and then select “Run Selected Tests”
1. The result(s) will be updated as each test finishes