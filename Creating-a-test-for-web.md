## Add configuration file

1 . In the project directory, right click the folder <i>tests</i> that is located under <i>src</i>. Choose <i>New > Directory</i>. Name it <i>resources</i>.

2 . Right click the new <i>resources</i> -directory. Choose <i>Mark Directory As > Test Resources Root</i>.

3 . Right click the <i>resources</i>-directory again. Choose <i>New > File </i>. Name it <i>config.xml</i>.

4 . Open the <i>config.xml</i>-file. Add the following root element to it:
    
    <config>
    
    </config>

The <i>config.xml</i> file is used for configuration concerning the whole setup of the test project.
Everything we add to the config.xml file should be put within the `<config>` root element start and ending tag. 

### Add the webpage url
 
Add the following to the config.xml file:

```
<properties>
    <property name="url.mainpage" value="https://pigeon-apitest.github.io"/>
</properties>
```

The url that we set as the value of the <i>url.mainpage</i> property is the url which the driver will navigate to as we run the tests. 

#### Add a webdriver config
The webdriver configuration tells what driver to use when running the tests. In this example we´ll use ChromeDriver.
Add the following after the `</properties>` tag.    

    <drivers>
        <driver id="chrome" type="ChromeDriver"/>
    </drivers>

<i>Using ChromeDriver requires that you have Chrome browser installed on your computer.
If you want to use another version of Chrome to run your tests, please [read here](http://chromedriver.chromium.org/downloads) to see which driver version is compatible with which Chrome browser version.</i>

The config.xml file should now look like this:
    
    <config>
        <properties>
            <property name="mainpage.url" value="https://pigeon-apitest.github.io"/>
        </properties>
        <drivers>
            <driver id="chrome" type="ChromeDriver"/>
        </drivers>
    </config>

### Adding BaseTest class
1 . Under src/main right click the folder named <i>java</i>. Choose <i>New > Java Class</i>. Name it <i>BaseTest</i>.


2 . The new class should be opened automatically and should look like this:

```
public class BaseTest {
}
```
Edit the class so it looks like this:
```
public class BaseTest extends BaseTestCase {
}
```
The keyword ```extends``` is used to inherit properties of another class. In this case we want <i>BaseTest</i> to inherit the properties of <i>BaseTestCase</i>. <i>BaseTestCase</i> is a class that is defined within the Pigeon framework. 
It contains methods and properties that handles the basic configuration for being able to create and run the automated tests. 

3 . If everything is setup properly there should be a red line underscoring the class declaration. 
This is happening because there are methods in the superclass <i>BaseTestCase</i> that needs to be implemented in the subclass <i>BaseTest</i>.
If you place the marker on the line and push ```alt+enter``` it should automatically implement the following methods for you:
```
 @Override
    protected String getDriverConfigId() {
        return null;
    }

    @Override
    protected String getConfigFile() {
        return null;
    }

    @Override
    protected void initPages(AutomationDriver driver) {

    }   
```
We now need to modify these methods so that they return the correct values.

4 . The ```getConfigFile()``` method should return the path to the configuration xml file that you created in a previous step.
It should therefore look like this:
```
@Override
protected String getConfigFile() {
    return "config.xml";
}
```

5 . The ```getDriverConfigId()``` method should return the <i>id</i> of the driver config that we want to use. It´s defined in the configuration xml file. 
We want to use ChromeDriver to run test in Chrome. In the <i>config.xml</i> file we gave it the id <i>chrome</i>. 
The whole method should therefore look like this:

```
 @Override
    protected String getDriverConfigId() {
        return "chrome";
    }
```

6 . The ```initPages()``` method should be implemented for initialization of the page objects.


### Adding PageObject class
In the page object we specify what actions we want to take on a specific page, by creating different methods. 
We'll call these methods later from within our different tests.
 

1 . Under <i>src/main</i> right click the folder <i>java</i>. Choose <i>New > Package</i>. Name it <i>pages</i>. 

2 . Right click <i>pages</i>. Choose <i>New > Java class</i>. Name it <i>MainPage</i>. This will be our first page object.

3 . Edit the MainPage so it extends BasePageObject. It should look like this:
    
```
public class MainPage extends BasePageObject {
}
```
<i>The BasePageObject class is also defined within the Pigeon framework. It contains basic functionality that is common for every page object.</i>

4 . A red line should be underscoring the class declaration.

a) Place marker on the line.

b) Press ```alt+enter```. 

c) Method ```isPageLoaded()``` is implemented. 

The red line is still present. Perform previous steps again. 

This time a constructor is implemented that matches the one in the superclass.
Finally it should look like this:
```
 public MainPage(AutomationDriver driver) {
         super(driver);
     }
 
 public boolean isPageLoaded() {
         return false;
     }
```
In the method ```ìsPageLoaded()``` we can later implement some actions to check if the page has loaded correctly, before starting to interact with different elements on the page.  


### Declaring WebElements
1 . In MainPage declare a class field of type WebElement:
```
private WebElement button;
 ```
 ```WebElement``` is the type of variable that we are declaring. ```button``` is the name of the variable, you can choose to name it whatever you like.
 If the word <i>WebElement</i> is colored red, place the marker on top of it, press ```alt+enter``` and it will import the WebElement class.
 
 The class should look like this:
 ```
 public class MainPage extends BasePageObject {
 
     private WebElement button;
     
     public MainPage(AutomationDriver driver) {
         super(driver);
     }
 
     public boolean isPageLoaded() {
         return false;
     }
 }
 ```
 
2 . Right above the WebElement declaration add the following line:
 ```
@FindBy()
 ```
 If its colored red, place the marker on it and press ```alt+enter```. Choose <i>Import Class</i>.
 Choose to import from `org.openqa.selenium.support`
 
 
 It should all together look like this:
  ```
 @FindBy()
 private WebElement button;
  ```
 ```@FindBy``` is an annotation defined by Selenium. It is used to help connect the WebElement variable to a element in the GUI of the webpage or the application. 
 Inside the parantheses we'll put a locator, the way of how to locate the element on the page.
 In this example we will look for the element by the value of its id. Therefore modify the annotation so it looks as follows:
 
 ```@FindBy(id="")```
 
 Other locators you can use are xpath, classname, text etc.
 For more detailed instructions of how to locate elements, see following links.
 * [Test Automation University: Web Element Locator Strategies](https://testautomationu.applitools.com/web-element-locator-strategies/) 
 * [Selenium_tutorial-locators](https://www.protechtraining.com/content/selenium_tutorial-locators) 
 
 ### Finding the ID of a WebElement
 Now it´s time to head over to the webpage that we want to automate. 
 
 1 . Navigate to https://pigeon-apitest.github.io.
 
 2 . When the page is open, locate the button in the upper left corner, under the text that says <i>Show element</i>.
 
 3 . Right click on it. Choose <i>Inspect</i> or <i>Inspect element</i>. 
 
 A console will open up to the right or at the bottom of the page depending on what browser you're using. What you see in this console is the DOM-tree, a tree of all html tags/objects on the page. What is currently highlighted is the button that you just chose to inspect.
 
 4 . Locate the id-attribute of the button element, it should say ```id="showelement"```.
 The value of of this attribute is <i>showelement</i>.
 
 5 . Return to the MainPage class in the java project. Add the value of the id-attribute to the @FindBy annotation above the button WebElement declaration. It should look like this:

```
@FindBy(id = "showelement")
private WebElement button;
```
 
### Confirming that the page is loaded
Before we try to call actions on the button-element, we want to make sure that the page has loaded correctly. 

#### Finding the element
1 . Head back to https://pigeon-apitest.github.io.

2 . Choose to inspect the text on the top of the page that says <i>Main</i>.

A new line will be highlighted in the console. As you can see this element has no ID attribute. It has a class attribute. 
As the value of the class attribute can be shared amongst many other elements we don´t want to use this as a locator, as it could perform the action on a unexpected element and give us a failing test result. 
What we can use instead is a <i>XPath-locator</i>. A XPath consists of a path describing the position of the element in the DOM-tree structure. 

3 . Right click on the highlighted line and choose <i>Copy > XPath</i>

4 . Return to <i>MainPage</i> in the java project.

5 . Add a new WebElement declaration under the existing declaration. Name the variable <i>pageTitle</i>.

6 . Add a @FindyBy-annotation with an Xpath locator with value of the string that you just copied from the DOM of the page.

All together it should look like this:

```
@FindBy(xpath = "//*[@id="page-wrapper"]/div[1]/div[2]/h1")
private WebElement pageTitle;
 ```
 
#### Adding an action

No we'll add som code to check if the title of the page that says "Main" is present at the page. If it's present we will assume that the page has loaded correctly. 

1 . Inside the curly brackets of the ```isPageLoaded()``` method, change the return statement to look like this:

```
return elementHelper.isElementDisplayedWithinTime(pageTitle, 3000);
```
* The <b>ElementHelper</b> class contains all methods that can be used to interact with elements on the page. Therefore we have to call these methods upon a ElementHelper object.

The ```isElementDisplayedWithinTime()``` method checks if the element is displayed on the page within the time span that is set as the second parameter within the parantheses of the method call. 

Altogether the method should look like this:
```
public boolean isPageLoaded() {
    return elementHelper.isElementDisplayedWithinTime(pageTitle,3000);
}
```
### Clicking the button
As we have now added code that checks if the page has loaded correctly, we´ll now add a method for interacting with the button element that we declared above. 

1 . Under the method ```isPageLoaded()``` add the following method:

```
public boolean clickButton() {
}
```
This is the method from which we'll perform a click action on the button element. 


2 . Inside the curly brackets of the `clickButton() method add the following line:
```
return elementHelper.clickWithinTime(button, 2000);
```

The ```clickWithinTime()``` method is a click method with dynamic waiting time. The first parameter that is sent within the parantheses is the element on which to perform the click. The second parameter is the time in milliseconds that the driver will wait for element for the element to be clickable. 

By placing the keyword `return` before the method call we send the returning value of the `clickWithinTime()` as a returning value of the `clickButton()`. 

Altogether the code should look like this:
```
public boolean clickButton() {
    return elementHelper.clickWithinTime(button, 2000);
}
```

### Verify that hidden element is visible
As a final step of the test we want to check that after clicking the button the hidden element beside the button becomes visible. 

1 . Add a new WebElement declaration in the MainPage class.
```
protected WebElement hiddenElement;
```
2 . Go to https://pigeon-apitest.github.io again.

3 . Click the button in the upper left corner. 

4 . Another orange button should appear immediately directly to the right of the button you just clicked. 

5 . Right click this orange button and choose <i>inspect</i>. 

6 . In the console that opens up, locate the id tag of the element and copy the value inside it. 

7 . In MainPage class, add a FindBy annotation above the <i>hiddenElement</i> decalration, with ID-locator inside the parantheses. Paste the value of the id you just pasted from the webpage, inside the quotation marks:
```
@FindBy(id = "clickableelement")
protected WebElement hiddenElement;
```

8 .  Add the following method to the MainPage class:
```
public boolean isHiddenElementVisible() {
}
```

9 . In the body of the method return a call to the ```isElementDisplayedWithinTime()``` method from the ElementHelper class, passing the correct arguments. The whole method should look like this:
```
public boolean isHiddenElementDisplayed() {
return elementHelper.isElementDisplayedWithinTime(hiddenElement, 2000);
}
```

### Writing the tests
It´s now time to add our first test class. From this class we´ll add the different executable tests. 

1 .  Under <i>src/test</i> right click the folder <i>java</i>. Choose <i>New > Java Class</i>. Name it <i>Tests</i>.

2 . Edit the class declaration so it extends the <i>BaseTest</i> class. It should look like this:
```
public class Tests extends BaseTest {
}
```
The BaseTest class is the one we created in previous steps. As we extend our test class with our <i>BaseTest</i> class, we can access all our page object methods from there.
 
#### Writing a test method declaration
3 . Add the following method declaration inside the class:

```
public void showHiddenElement(AutomationDriver driver) {
}
```
In order to make this method a executable test we have to add a special annotation to it.

4 . Add the following annotation above the test method declaration:
```
@Test(dataProvider = "getDriver")
```
The whole method declaration should now look like this:
```
@Test(dataProvider = "getDriver")
public void showHiddenElement(AutomationDriver driver) {
}
```
Within this method we will now perform the different test steps. If any of the steps fails it will break the execution of the test, mark the whole test as failed. 

#### Writing the test steps
 
For each step of the test we will call a method in our MainPage object, that corresponds to what type of action we want to take.
We will call these methods as a part of an TestNG-assert method call, so that we can handle the outcome of the action in a way that is correct for our test purpose. 

1 . Add the following line to the body of the test method:

    Assert.assertTrue(mainPage.isPageLoaded(), "The page did not load correctly");
    
The `Assert.assertTrue()` takes two parameters, a variable of type `Boolean` and a variable of type `String`.    
* If the boolean value that is passed is `true`, the test step is considered successful and execution of the test will proceed. 
* If the boolean value that is passed is `false, the step is considered failed and the execution will stop. The string that is passed as an argument to the assert-method call will be presented in the log as a part of a fail-message. 

[Read here](https://www.softwaretestingmaterial.com/testng-asserts/) learn about the different TestNG-assert methods that you can use. 

As the method `isPageLoaded()` that we call upon our mainPage object returns a boolean, we can easily send this method call as a parameter to the assert-method. 

1 . Add the following two lines to the method body:
    
    Assert.assertTrue(mainPage.clickButton(), "The button was not clickable");
    Assert.assertTrue(mainPage.isHiddenElementVisible(), "The element was not visible after clicking the button");
    
The whole method should now look like this:

    @Test(dataProvider = "getDriver")
    public void showHiddenElement(AutomationDriver driver) {
        Assert.assertTrue(mainPage.isPageLoaded(), "The page did not load correctly");
        Assert.assertTrue(mainPage.clickButton(), "The button was not clickable");
        Assert.assertTrue(mainPage.isHiddenElementVisible(), "The element was not visible after clicking the button");
    }

As you can see the method now contains the three test steps that is required for this test to be complete. 
We can now run this test by right-clicking anywhere in the method body, or by clicking the play button that is visible to the left of the method. 

If you´ve successfully followed the above steps, the browser will open up, the driver will perform the different actions on the page, the execution of the test will end with a successful result. 

### Add video recorder (optional)
 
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