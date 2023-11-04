Welcome to the Selenium-Functions wiki!
# Selenium with TestNG Framework and Maven Setup

## Introduction

This document provides a step-by-step guide for setting up a Selenium automation framework with TestNG, Maven, and Extent Report integration. This framework will help you automate web application testing using the Eclipse IDE. The guide is designed to be easily understandable and followable.

## Prerequisites

Before we begin, make sure you have the following prerequisites installed on your system:

- Java Development Kit (JDK)
- Eclipse IDE
- Maven
- Chrome or Firefox web browser (for Selenium WebDriver)
- An internet connection to download necessary dependencies

## Maven Project Setup

### Step 1: Create a New Maven Project

1. Open Eclipse IDE.

2. Create a new Maven project by going to `File > New > Other... > Maven > Maven Project`.

3. Choose the "Create a simple project (skip archetype selection)" option and click "Next."

4. Enter the Group Id and Artifact Id for your project and click "Finish."

### Step 2: Configure the `pom.xml` File

Open the `pom.xml` file in your Maven project, and add the following dependencies:

```xml
<dependencies>
    <!-- Selenium WebDriver -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>3.141.59</version>
    </dependency>

    <!-- TestNG -->
    <dependency>
        <groupId>org.testng</groupId>
        <artifactId>testng</artifactId>
        <version>7.4.0</version>
    </dependency>

    <!-- Extent Report -->
    <dependency>
        <groupId>com.aventstack</groupId>
        <artifactId>extentreports</artifactId>
        <version>5.0.6</version>
    </dependency>
</dependencies>
```

Save the `pom.xml` file, and Eclipse will automatically download and manage the required dependencies.

### Step 3: Create TestNG Test Classes

Create TestNG test classes in your Maven project for your web automation tests. You can right-click on the project, go to `New > Class`, and select "TestNG Class" to create a new test class.

### Step 4: Write Test Cases

Write your test cases in the TestNG test classes using Selenium WebDriver and TestNG annotations.

### Step 5: Configure TestNG Suite

Create an XML suite file to configure your TestNG tests. Right-click on your project, select `New > Other... > TestNG > TestNG Suite`, and create a TestNG XML file. Define your test classes and suites in this XML file.

## Extent Report Integration

### Step 6: Extent Report Setup

You can set up Extent Reports for enhanced test reporting.

1. Create a `Listener` class that implements the TestNG `ITestListener` interface to generate Extent Report. This class will create HTML reports during test execution.

2. Add Extent Report setup and configuration in your TestNG listener class.

## Running Tests

### Step 7: Run TestNG Tests

1. Right-click on your TestNG XML suite file and select "Run As > TestNG Suite" to execute your tests.

### Step 8: View Extent Reports

After test execution, you can find the Extent Reports in a specified directory. Open the HTML reports to view the test results.

## Conclusion

You have successfully set up a Selenium automation framework with TestNG, Maven, and Extent Report integration in the Eclipse IDE. You can now create and run automated tests for web applications and generate detailed test reports. Make sure to consult the Selenium, TestNG, and Extent Report documentation for more details and customization options.

Happy testing!