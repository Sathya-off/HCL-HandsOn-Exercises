# Question 8: Failure Handling, Screenshots, Logging and TestNG Listeners

## Scenario

A software testing team executes 500 automated test cases every night. Some tests fail due to element not found errors, browser timeouts, incorrect expected results, and application server errors. The team wants a centralized failure-reporting mechanism to capture detailed information whenever a test fails.

### Task 36: How will you capture screenshots automatically when a test fails?

Selenium provides the `TakesScreenshot` interface to capture screenshots. We can integrate it with TestNG's `ITestListener` interface to automatically take a screenshot whenever a test fails.

**Example:**

```java
File screenshot = ((TakesScreenshot) driver)
        .getScreenshotAs(OutputType.FILE);

Files.copy(
        screenshot.toPath(),
        Paths.get("test-output/screenshots/failure.png"),
        StandardCopyOption.REPLACE_EXISTING
);
```

The screenshot can be saved in a separate folder for debugging.

### Task 37: Explain the role of ITestListener and ISuiteListener.

**ITestListener:**

- Monitors individual test execution.
- `onTestStart()` runs when a test starts.
- `onTestSuccess()` runs when a test passes.
- `onTestFailure()` runs when a test fails.
- `onTestSkipped()` runs when a test is skipped.

**ISuiteListener:**

- Monitors the complete TestNG test suite.
- `onStart()` runs before the suite starts.
- `onFinish()` runs after the suite finishes.
- Helps manage suite-level setup and reporting.

**Difference:**

| ITestListener | ISuiteListener |
|---|---|
| Works at individual test level | Works at suite level |
| Handles test pass and failure events | Handles suite start and finish events |
| Useful for screenshots and test logs | Useful for overall execution reporting |

### Task 38: How will you integrate Log4j for execution logging?

Log4j is a logging framework used to record information about test execution.

It helps identify errors and understand the execution flow.

**Maven dependencies:**

Add the following dependencies inside `pom.xml`:

```xml
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-api</artifactId>
    <version>2.25.2</version>
</dependency>

<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>2.25.2</version>
</dependency>
```

**Java example:**

```java
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

public class LoginTest {

    private static final Logger log =
            LogManager.getLogger(LoginTest.class);

    public void login() {

        log.info("Login test started");

        log.info("Entering username");

        log.info("Entering password");

        log.info("Login test completed");
    }
}
```

Common logging levels include:

- `info()` - General execution information.
- `warn()` - Warning messages.
- `error()` - Error messages.
- `debug()` - Detailed debugging information.

### Task 39: Explain how exception handling can improve automation reliability.

Exception handling helps manage unexpected errors during test execution without immediately stopping the entire automation process.

Java provides `try`, `catch`, and `finally` blocks for handling exceptions.

**Example:**

```java
try {
    driver.findElement(By.id("loginButton")).click();

} catch (NoSuchElementException e) {

    System.out.println("Login button not found");

} finally {

    System.out.println("Execution completed");
}
```

**Benefits:**

1. Helps handle unexpected errors.
2. Provides meaningful error messages.
3. Makes debugging easier.
4. Helps perform cleanup operations.
5. Improves test execution reliability.

For failed test cases, we should record the error and allow TestNG to report the failure instead of silently ignoring it.

### Task 40: Design a reporting mechanism that captures test name, failure reason, screenshot and execution timestamp.

We can create a centralized reporting mechanism using TestNG listeners, Selenium screenshots, and Log4j.

The listener captures the test name, failure reason, screenshot, and timestamp whenever a test fails.

**ScreenshotListener.java**

```java
package com.employee.listeners;

import org.testng.ITestListener;
import org.testng.ITestResult;

import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.OutputType;

import java.io.File;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class ScreenshotListener implements ITestListener {

    private static final Logger log =
            LogManager.getLogger(ScreenshotListener.class);

    @Override
    public void onTestFailure(ITestResult result) {

        String testName = result.getName();

        String timestamp = LocalDateTime.now().format(
                DateTimeFormatter.ofPattern("yyyyMMdd_HHmmss")
        );

        System.out.println("Test Failed: " + testName);

        System.out.println(
                "Failure Reason: " + result.getThrowable()
        );

        System.out.println("Timestamp: " + timestamp);

        log.error(
                "Test failed: " + testName,
                result.getThrowable()
        );

        try {

            WebDriver driver = (WebDriver)
                    result.getTestContext().getAttribute("driver");

            if (driver != null) {

                File screenshot = ((TakesScreenshot) driver)
                        .getScreenshotAs(OutputType.FILE);

                Path folder = Paths.get(
                        "test-output",
                        "screenshots"
                );

                Files.createDirectories(folder);

                Path destination = folder.resolve(
                        testName + "_" + timestamp + ".png"
                );

                Files.copy(
                        screenshot.toPath(),
                        destination
                );

                log.info(
                        "Screenshot saved at: " + destination
                );
            }

        } catch (Exception e) {

            log.error("Unable to capture screenshot", e);
        }
    }
}
```

**BaseTest.java**

The WebDriver instance must be stored in the TestNG context so that the listener can access it.

```java
@BeforeMethod
public void setUp(ITestContext context) {

    driver = new ChromeDriver();

    context.setAttribute("driver", driver);
}

@AfterMethod
public void tearDown() {

    if (driver != null) {
        driver.quit();
    }
}
```

**Register the listener in testng.xml:**

```xml
<suite name="Automation Suite">

    <listeners>
        <listener class-name=
        "com.employee.listeners.ScreenshotListener"/>
    </listeners>

    <test name="Employee Tests">
        <classes>
            <class name="com.employee.tests.Employeetest"/>
        </classes>
    </test>

</suite>
```

**Expected report information:**

| Field | Captured Information |
|---|---|
| Test Name | Failed test method name |
| Failure Reason | Exception or assertion error |
| Screenshot | Screenshot file path |
| Timestamp | Date and time of failure |
| Execution Status | Failed |

This mechanism helps the testing team identify failures quickly and makes debugging easier.

## Conclusion

TestNG listeners, Selenium screenshots, Log4j logging, and exception handling help create a reliable automation reporting mechanism. They provide detailed failure information, simplify debugging, and improve the overall quality of automation testing.
