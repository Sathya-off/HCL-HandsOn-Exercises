# Question 9: Cross-Browser Testing and Parallel Execution

## Scenario

An employee management application must work across Chrome, Firefox, and Edge browsers. The application works correctly in Chrome but fails in Firefox and Edge. The testing team wants to execute the same automation tests simultaneously across all three browsers.

### Task 41: Explain how to configure ChromeDriver, FirefoxDriver, and EdgeDriver.

Selenium WebDriver provides different browser driver classes to automate different browsers.

- `ChromeDriver` is used to automate Google Chrome.
- `FirefoxDriver` is used to automate Mozilla Firefox.
- `EdgeDriver` is used to automate Microsoft Edge.

**Java example:**

```java
WebDriver driver;

// Chrome
driver = new ChromeDriver();

// Firefox
driver = new FirefoxDriver();

// Edge
driver = new EdgeDriver();
```

Selenium Manager can automatically manage compatible browser drivers in supported Selenium versions.

### Task 42: Design browser parameterization using TestNG XML.

TestNG allows us to pass browser names as parameters through the `testng.xml` file.

This helps execute the same test with different browsers without changing the test code.

**testng.xml:**

```xml
<suite name="Cross Browser Suite">

    <test name="Chrome Test">
        <parameter name="browser" value="chrome"/>
        <classes>
            <class name="com.employee.tests.CrossBrowserTest"/>
        </classes>
    </test>

    <test name="Firefox Test">
        <parameter name="browser" value="firefox"/>
        <classes>
            <class name="com.employee.tests.CrossBrowserTest"/>
        </classes>
    </test>

    <test name="Edge Test">
        <parameter name="browser" value="edge"/>
        <classes>
            <class name="com.employee.tests.CrossBrowserTest"/>
        </classes>
    </test>

</suite>
```

**Java example:**

```java
package com.employee.tests;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.edge.EdgeDriver;

import org.testng.annotations.Parameters;
import org.testng.annotations.Test;

public class CrossBrowserTest {

    WebDriver driver;

    @Test
    @Parameters("browser")
    public void openApplication(String browser) {

        if (browser.equalsIgnoreCase("chrome")) {

            driver = new ChromeDriver();

        } else if (browser.equalsIgnoreCase("firefox")) {

            driver = new FirefoxDriver();

        } else if (browser.equalsIgnoreCase("edge")) {

            driver = new EdgeDriver();

        } else {

            throw new IllegalArgumentException(
                    "Unsupported browser: " + browser
            );
        }

        driver.get("https://example.com");

        System.out.println(
                "Application opened in " + browser
        );

        driver.quit();
    }
}
```

### Task 43: Explain parallel execution configuration using TestNG.

TestNG supports parallel execution, which allows multiple tests to run simultaneously.

We can configure parallel execution using the `parallel` and `thread-count` attributes in `testng.xml`.

**Example:**

```xml
<suite name="Parallel Test Suite"
       parallel="tests"
       thread-count="3">

    <test name="Chrome Test">
        <parameter name="browser" value="chrome"/>
        <classes>
            <class name="com.employee.tests.CrossBrowserTest"/>
        </classes>
    </test>

    <test name="Firefox Test">
        <parameter name="browser" value="firefox"/>
        <classes>
            <class name="com.employee.tests.CrossBrowserTest"/>
        </classes>
    </test>

    <test name="Edge Test">
        <parameter name="browser" value="edge"/>
        <classes>
            <class name="com.employee.tests.CrossBrowserTest"/>
        </classes>
    </test>

</suite>
```

**Explanation:**

- `parallel="tests"` allows different TestNG tests to execute simultaneously.
- `thread-count="3"` allows up to three threads to run at the same time.
- Each test uses a different browser.

Parallel execution reduces overall testing time.

### Task 44: Identify possible reasons for browser-specific failures.

An application may behave differently across browsers due to several reasons.

**Common reasons:**

1. Different browser versions.
2. Browser-specific JavaScript behavior.
3. Unsupported CSS properties.
4. Different element rendering.
5. Incorrect XPath or CSS selectors.
6. Timing and synchronization issues.
7. Browser compatibility problems.
8. Different handling of alerts, windows, and frames.

**Solution:**

We should verify browser compatibility, use reliable locators, implement explicit waits, and test the application across supported browser versions.

### Task 45: Design a cross-browser execution strategy with separate reports for each browser.

A cross-browser testing strategy should execute the same test cases across Chrome, Firefox, and Edge.

**Execution strategy:**

1. Create reusable test scripts.
2. Configure browser selection using TestNG parameters.
3. Run tests in parallel using TestNG.
4. Maintain separate WebDriver instances for each browser.
5. Capture screenshots whenever tests fail.
6. Generate separate reports for each browser.
7. Compare test results to identify browser-specific issues.

**Example project structure:**

```text
CrossBrowserAutomation/
│
├── src/main/java/
│   └── com/employee/base/
│       └── DriverFactory.java
│
├── src/test/java/
│   └── com/employee/tests/
│       └── CrossBrowserTest.java
│
├── test-output/
│   ├── chrome-report/
│   ├── firefox-report/
│   └── edge-report/
│
├── testng.xml
└── pom.xml
```

**DriverFactory.java**

We can create a reusable class to initialize different browsers.

```java
package com.employee.base;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.edge.EdgeDriver;

public class DriverFactory {

    public static WebDriver createDriver(String browser) {

        if (browser.equalsIgnoreCase("chrome")) {

            return new ChromeDriver();

        } else if (browser.equalsIgnoreCase("firefox")) {

            return new FirefoxDriver();

        } else if (browser.equalsIgnoreCase("edge")) {

            return new EdgeDriver();

        } else {

            throw new IllegalArgumentException(
                    "Invalid browser name: " + browser
            );
        }
    }
}
```

**Benefits of cross-browser testing:**

- Ensures application compatibility.
- Identifies browser-specific issues.
- Improves application quality.
- Reduces manual testing effort.
- Saves execution time through parallel testing.

Separate reporting can be configured using browser-specific report names or output directories in the reporting framework.

## Conclusion

Cross-browser testing ensures that an application works correctly across different browsers. Selenium WebDriver and TestNG parameters help automate multiple browsers, while parallel execution reduces testing time. Separate reports make it easier to identify and fix browser-specific failures.
