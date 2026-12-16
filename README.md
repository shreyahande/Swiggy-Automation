# Swiggy-Automation
Automation testing project for the Swiggy application using Selenium WebDriver, Java, TestNG, and Maven. Includes automated test scripts to validate application functionality, user interactions, and end-to-end workflows.

Technologies and Tools used:
  Language: Java
  Test Automation Tool: Selenium WebDriver
  Test Automation Framework: Cucumber
  Design Pattern: Page Object Model
  Build Management Tool: Maven
  Logging Framework: Log4j
  Reporting Library: Cucumber Extent Reporter
  IDE: Eclipse
  Code Quality Detector: Sonar Lint		

Project Structure:
+---Swiggy-Automation
    |
    +---src
    |    +---test
    |	  |    +---java
    |	  |    |    \---runner
    |	  |	    |        \---TestRunner.java
    |    |    +---resources
    |    |	    |    \---features
    |    |    |        \---*.feature
    |    +---main
    |    |    +---java
    |    |    |    \---pageobjects
    |    |    |    |    \---*.java
    |    |    |    \---stepdefs
    |    |    |    |    \---*.java
    |    |    |    |---utilities
    |    |    |    |    \---Helper.java
    |    |    |    |    \---Browser.java
    +---src
    |
    +---target
    |
    +---log4j.properties
    |
    +---pom.xml
    |
    +---readme.md
    |
