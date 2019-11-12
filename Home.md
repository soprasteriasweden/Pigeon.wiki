## Requirements

* JDK 1.8
* Intellij
* Maven

For running tests on mobile devices:
* Appium (Install via npm or Appium Desktop)
* iOS-specific: MacOSX. XCode w/ Command Line Tools
* Android-specific: Mac OSX or Windows or Linux. Android SDK ≥ 16

## Building the jar
1. Clone repo from terminal/cmd:

`git clone https://github.com/soprasteriasweden/Pigeon.git`

2. Open terminal and navigate to <i>webdriver-core</i> in project directory. 

3. Run command:
`mvn clean install`

## Setting up the project

1. Start new maven project in preferred IDE.

2. Add dependency for the pigeon library in pom.xml:

```
<dependencies>
   <dependency>
      <groupId>se.soprasteria</groupId>
      <artifactId>pigeon</artifactId>
      <version>@release.version@</version>
   </dependency>
</dependencies>
```

If maven project is not automatically imported, do it manually.

## Pigeon diagram

![Pigeon Diragram](https://raw.githubusercontent.com/soprasteriasweden/Pigeon/master/docs/Pigeon.jpg)