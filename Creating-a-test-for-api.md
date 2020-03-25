## Add configuration file

### Add Driver for API
 
Add the following to the config.xml file:

```
<properties>
    <driver id="api"/>
</properties>
```

the property will start Api config automatically when the Test is running. 

### Adding ApiBaseTestCase class
1 . Under src/main right click the folder named <i>java</i>. Choose <i>New > 
Java Class</i>. Name it <i>BaseTest</i>.


2 . The new class should be opened automatically and should look like this:

```
public class BaseTest {
}
```
Edit the class so it looks like this:
```
public class BaseTest extends ApiBaseTestCase {
}
```
The keyword ```extends``` is used to inherit properties of another class. 
In this case we want <i>BaseTest</i> to inherit the properties of 
<i>ApiBaseTestCase</i>. <i>ApiBaseTestCase</i> is a class that is defined within the Pigeon framework. 
It contains methods and properties that handles the basic configuration for being able to create and run the automated tests. 

3 . If everything is setup properly there should be a red line underscoring the class declaration. 
This is happening because there are methods in the superclass <i>ApiBaseTestCase</i> 
that needs to be implemented in the subclass <i>BaseTest</i>.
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
        return "api";
    }
```

6 . The ```initPages()``` method should be implemented for initialization of the page objects.

### Adding APITest class

Under <i>src/main</i> right click the folder <i>java</i>. Choose <i>New > Package</i>.
 Name it <i>APITestURL</i>. 

It should look like this:
    
```
public class APITestURL {
}
```

Create method isPageLoaded and add queryParams and URL address , we using RestAssured 
to see if the test is getting information from specific URL and query in header.

Finally it should look like this:
```
 public ValidatableResponse isPageLoaded() {
         HashMap<String, String> map = new HashMap();
         map.put("key", "e5879e12bc684f5fb52b4f4a8f81e616");
         map.put("stationsonly", "True");
         map.put("searchstring", "Fenixvägen");
         map.put("maxresults", "1");
 
         return given()
                 .queryParams(map)
                 .get("https://api.sl.se/api2/typeahead.json").then();
     }
```
add APITestURL to initPages method in  APITestCase class.

```
public APITestURL apiTestURL;

@Override
protected void initPages(AutomationDriver driver) {
     apiTestURL = new APITestURL();
}
```
### Writing the tests
It´s now time to add our first test class. From this class we´ll add the different executable tests. 

1 .  Under <i>src/test</i> right click the folder <i>java</i>. Choose <i>New > Java Class</i>.
Name it <i>APITestClass</i>.

2 . Edit the class declaration so it extends the <i>APITestCase</i> class. It should look like this:
```
public class APITestClass extends APITestCase {
}
```
Add the following line to the body of the test method:

```
@Test
public void isPageLoaded() {
     apiTestURL.isPageLoaded().assertThat().statusCode(200);
}
```
it will check if the test is loading the specific URL that given and checks for statusCode 200.