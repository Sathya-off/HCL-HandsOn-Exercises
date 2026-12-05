# Question 7: Designing an Automation Framework Using Page Object Model

## Scenario

An IT company is automating a large e-commerce application containing multiple modules:

- Login
- Product Search
- Add to Cart
- Payment
- Order Confirmation

Initially, all Selenium scripts are written in a single Java class. Whenever the application UI changes, the testing team must modify multiple test scripts. This creates code duplication and maintenance problems.

## Task 31: Identify the limitations of the existing automation architecture.

Writing all Selenium scripts in a single Java class creates several problems.

**Limitations:**

1. **Code Duplication:** The same code may be repeated in multiple test cases.
2. **Difficult Maintenance:** Changes in the application UI require modifications in many test scripts.
3. **Poor Readability:** A single class containing many test cases becomes difficult to understand.
4. **Low Reusability:** Common methods cannot be easily reused.
5. **Difficult Debugging:** Finding and fixing errors becomes more complicated.
6. **Poor Scalability:** Adding new application modules increases code complexity.

**Explanation:**

The Page Object Model helps solve these problems by separating page-related elements and actions from test scripts.

## Task 32: Design a Page Object Model (POM)-based framework.

Page Object Model is a design pattern in Selenium that creates separate Java classes for individual application pages.

Each page class contains web elements and methods related to that page.

**Example:**

```java
// LoginPage.java

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;

public class LoginPage {

    WebDriver driver;

    By username = By.id("username");
    By password = By.id("password");
    By loginButton = By.id("login");

    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }

    public void enterUsername(String user) {
        driver.findElement(username).sendKeys(user);
    }

    public void enterPassword(String pass) {
        driver.findElement(password).sendKeys(pass);
    }

    public void clickLogin() {
        driver.findElement(loginButton).click();
    }
}
```

**Explanation:**

- `LoginPage` represents the login page.
- Locators identify the username, password, and login button.
- Methods perform actions on the web elements.
- The constructor receives the WebDriver instance.
- The same page class can be reused in multiple test cases.

## Task 33: Explain how Page Classes and Test Classes should be separated.

In POM, Page Classes and Test Classes have different responsibilities.

| Page Classes | Test Classes |
|---|---|
| Store web element locators. | Contain test cases. |
| Define page actions and methods. | Call methods from page classes. |
| Handle page interactions. | Verify expected results using assertions. |
| Improve code reusability. | Manage test execution. |

**Page Class Example:**

```java
// LoginPage.java

public void login(String user, String pass) {

    driver.findElement(By.id("username")).sendKeys(user);

    driver.findElement(By.id("password")).sendKeys(pass);

    driver.findElement(By.id("login")).click();
}
```

**Test Class Example:**

```java
// LoginTest.java

import org.testng.annotations.Test;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class LoginTest {

    @Test
    public void verifyLogin() {

        WebDriver driver = new ChromeDriver();

        try {

            driver.get("https://example.com/login");

            LoginPage loginPage = new LoginPage(driver);

            loginPage.login("admin", "admin123");

            System.out.println("Login test executed successfully");

        } finally {

            driver.quit();
        }
    }
}
```

**Explanation:**

- The Page Class contains locators and reusable actions.
- The Test Class contains test execution logic.
- TestNG annotations manage test execution.
- This separation makes the framework easier to maintain and understand.

## Task 34: Explain the role of PageFactory and Object Repository.

**1. PageFactory**

PageFactory is a Selenium class used to initialize web elements in a Page Object Model framework.

It works with the `@FindBy` annotation to identify web elements.

**Java Code:**

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.FindBy;
import org.openqa.selenium.support.PageFactory;

public class LoginPage {

    WebDriver driver;

    @FindBy(id = "username")
    WebElement username;

    @FindBy(id = "password")
    WebElement password;

    @FindBy(id = "login")
    WebElement loginButton;

    public LoginPage(WebDriver driver) {

        this.driver = driver;

        PageFactory.initElements(driver, this);
    }

    public void login(String user, String pass) {

        username.sendKeys(user);

        password.sendKeys(pass);

        loginButton.click();
    }
}
```

**Explanation:**

- `@FindBy` identifies web elements using locators.
- `PageFactory.initElements()` initializes the web elements.
- It reduces repeated calls to `driver.findElement()`.
- It makes Page Classes cleaner and easier to maintain.

**2. Object Repository**

An Object Repository stores the locators of web elements in a centralized location.

For example, locators can be stored in a properties file.

**login.properties:**

```properties
username=id:username
password=id:password
loginButton=id:login
```

**Explanation:**

- It stores web element locator information.
- It avoids repeating locators in multiple test scripts.
- When an element locator changes, it can be updated centrally.
- It improves maintenance and reusability.

## Task 35: Propose a Maven project structure with TestNG integration and reusable utility classes.

A Maven-based Selenium framework can organize page classes, test classes, utilities, and configuration files into separate folders.

**Proposed Project Structure:**

```text
EcommerceAutomationFramework/
│
├── pom.xml
│
├── testng.xml
│
├── src/
│   │
│   ├── main/
│   │   ├── java/
│   │   │   ├── pages/
│   │   │   │   ├── LoginPage.java
│   │   │   │   ├── ProductSearchPage.java
│   │   │   │   ├── CartPage.java
│   │   │   │   ├── PaymentPage.java
│   │   │   │   └── OrderConfirmationPage.java
│   │   │   │
│   │   │   └── utilities/
│   │   │       ├── WaitUtils.java
│   │   │       ├── ScreenshotUtils.java
│   │   │       └── ConfigReader.java
│   │
│   └── test/
│       ├── java/
│       │   ├── base/
│       │   │   └── BaseTest.java
│       │   │
│       │   └── tests/
│       │       ├── LoginTest.java
│       │       ├── ProductSearchTest.java
│       │       ├── CartTest.java
│       │       ├── PaymentTest.java
│       │       └── OrderConfirmationTest.java
│       │
│       └── resources/
│           └── config.properties
│
└── test-output/
```

**Role of Important Components:**

| Component | Purpose |
|---|---|
| `pom.xml` | Manages Selenium, TestNG, and other dependencies. |
| `testng.xml` | Controls test execution. |
| `pages/` | Contains Page Object classes. |
| `tests/` | Contains TestNG test cases. |
| `base/` | Contains common browser setup and cleanup methods. |
| `utilities/` | Contains reusable methods such as waits and screenshots. |
| `resources/` | Stores configuration files. |
| `test-output/` | Stores test execution reports. |

**Example Maven Dependencies:**

```xml
<dependencies>

    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>4.54.0</version>
    </dependency>

    <dependency>
        <groupId>org.testng</groupId>
        <artifactId>testng</artifactId>
        <version>7.11.0</version>
        <scope>test</scope>
    </dependency>

</dependencies>
```

**Example testng.xml:**

```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">

<suite name="EcommerceTestSuite">

    <test name="EcommerceTests">

        <classes>
            <class name="tests.LoginTest"/>
            <class name="tests.ProductSearchTest"/>
            <class name="tests.CartTest"/>
            <class name="tests.PaymentTest"/>
            <class name="tests.OrderConfirmationTest"/>
        </classes>

    </test>

</suite>
```

**Explanation:**

- Maven manages project dependencies.
- TestNG manages test execution.
- Page Classes store reusable page actions.
- Test Classes execute and validate application functionality.
- Utility Classes provide common reusable methods.
- BaseTest manages browser initialization and cleanup.

This structure supports a maintainable and scalable Selenium automation framework.

## Conclusion

Page Object Model is an effective design pattern for developing maintainable Selenium automation frameworks. It separates page elements and actions from test scripts, reduces code duplication, and improves reusability. By integrating Maven, TestNG, PageFactory, and reusable utility classes, we can build a well-organized automation framework for large applications.
