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
    <property name="mainpage.url" value="https://pigeon-apitest.github.io"/>
</properties>
```

The url that we set as the value of the <i>mainpage.url</i> property is the url which the driver will navigate to as we run the tests. 

### Add a webdriver config
The webdriver configuration tells what driver to use when running the tests. In this example we´ll use ChromeDriver.
Add the following after the `</properties>`