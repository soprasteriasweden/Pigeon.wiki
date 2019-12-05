## Add configuration file

### Add Appium
 
Add the following to the config.xml file:

```
<properties>
    <property name="config.appium.automated" value="true"/>
</properties>
```

The property that we set as the value of the <i>config.appium.automated</i> the property will start Appium automatically for mobile devices when the Test is running. 

### Add Virtual keyboard (optional)
 
Add the following to the config.xml file:

```
<properties>
    <property name="config.android.virtual-keyboard" value="true"/>
</properties>
```

The property that we set as the value of the <i>config.android.virtual-keyboard</i> the property will install PigeonIME keyboard and override Appium default input method. By overriding the default input method, the framework inputs text by simulating keystrokes on a virtual keyboard instead of changing the element text attribute..


#### Add a Webdriver config
The Webdriver configuration tells what driver to use when running the tests. In this example, we´ll use AndroidDriver.

1 . Add the following after the `</properties>` tag. <i>Using AndroidDriver requires that you have Android Studio installed on your computer.

2 . Add URL with value `http://127.0.0.1:4723/wd/hub` to open the port for Appium.

3 . Open terminal/CMD and type adb devices

    List of devices attached
    RF8M20CMDRW	device
    
copy the name of device to `<capability name="udid" value="RF8M20CMDRW"/>` tag.

4 . Add `deviceType` `platformName` `deviceName` `browserName` `automationName`  to `</properties>` tag.

It should therefore look like this:

     <driver id="android" type="AndroidDriver" url="http://127.0.0.1:4723/wd/hub">
            <capability name="deviceType" value="phone"/>
            <capability name="platformName" value="Android"/>
            <capability name="deviceName" value="emulator-5554"/>
            <capability name="browserName" value="Chrome"/>
            <capability name="udid" value="RF8M20CMDRW"/>
            <capability name="automationName" value="uiautomator2"/>
      </driver>


### Add Screen Recorder (optional)
 
Add the following to the config.xml file:

```
<properties>
    <property name="config.video.record" value="true"/>
</properties>
```

VIDEO RECORDING FUNCTIONALITY IS A BETA FEATURE!

IT IS UNSTABLE AND NEED MORE TESTING.
 
Class with methods handling the video recording functionality. If property `config.video.record`
is set to value "true" in config.xml-file video recording will be saved whenever a test fails.

### Managing debuglevel when running tests
 
Add the following to the config.xml file:

```
<properties>
    <property name="debugLevel" value="IMAGES_FAIL"/>
</properties>
```

* The levels available.
     * CONSOLE       - just log out to console, nothing more. Console logging is enabled in all other options as well.
     * DRIVERLOG     - Capture log from webdriver
     * IMAGES_RESULT - Capture a screenshot of what was on screen when the test ended. Occurs on both pass and skip. It is the default level to set if no other level has been specified
     * IMAGES        - Capture screenshots on all events, this includes edits to page, clicks, types, opening pages, test pass/fail.
     * IMAGES_CLICKS - Capture screenshots on click and higher level events, this includes clicks, open pages, test pass/fail
     * IMAGES_PAGES  - Capture screenshots on pageloads and test pass/fails
     * IMAGES_FAIL  - Capture screenshots on pageloads and test fails