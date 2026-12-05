# Question 6: TestNG Configuration and Data-Driven Testing

## Scenario

A testing team is automating a login application using Selenium and TestNG. The application requires testing with multiple sets of usernames and passwords. The team also wants to manage test execution using TestNG annotations, priorities, dependencies, invocation counts, and parallel execution.

## Task 26: Explain the purpose of @DataProvider in TestNG.

`@DataProvider` is used to provide multiple sets of test data to a single test method. It helps perform data-driven testing without writing separate test methods for each set of input values.

**Java Code:**

```java
@DataProvider(name = "loginData")
public Object[][] getLoginData() {

    return new Object[][] {
        {"admin", "admin123"},
        {"user1", "user123"},
        {"student", "student123"}
    };
}
```

**Explanation:**

- `@DataProvider` supplies multiple test data sets.
- Each row represents one set of input values.
- The test method receives each data set automatically.
- It reduces code duplication and makes testing easier.

## Task 27: Write a TestNG test method to validate login with multiple datasets.

We can use `@DataProvider` with `@Test` to test login functionality using different usernames and passwords.

**Java Code:**

```java
import org.testng.annotations.DataProvider;
import org.testng.annotations.Test;

public class LoginTest {

    @DataProvider(name = "loginData")
    public Object[][] getLoginData() {

        return new Object[][] {
            {"admin", "admin123"},
            {"user1", "user123"},
            {"student", "student123"}
        };
    }

    @Test(dataProvider = "loginData")
    public void loginTest(String username, String password) {

        System.out.println("Username: " + username);
        System.out.println("Password: " + password);

        // Login validation logic can be added here.
    }
}
```

**Explanation:**

- The DataProvider supplies three sets of login details.
- The `loginTest()` method executes once for each data set.
- The username and password are passed as method parameters.
- This allows testing multiple login combinations using one test method.

## Task 28: Explain @BeforeMethod, @AfterMethod, and @Test annotations.

TestNG provides annotations to control the execution of test methods.

| Annotation | Purpose |
|---|---|
| `@BeforeMethod` | Executes before every test method. |
| `@AfterMethod` | Executes after every test method. |
| `@Test` | Identifies a method as a test method. |

**Java Code:**

```java
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.Test;

public class TestNGAnnotations {

    @BeforeMethod
    public void setup() {
        System.out.println("Browser setup");
    }

    @Test
    public void loginTest() {
        System.out.println("Executing login test");
    }

    @AfterMethod
    public void tearDown() {
        System.out.println("Closing browser");
    }
}
```

**Explanation:**

- `@BeforeMethod` runs before the test method.
- `@Test` executes the actual test.
- `@AfterMethod` runs after the test method.
- These annotations help organize test execution and browser setup and cleanup.

**Expected Output:**

```text
Browser setup
Executing login test
Closing browser
```

## Task 29: Explain priority, dependsOnMethods, and invocationCount in TestNG.

TestNG provides these attributes to control test execution.

**1. Priority**

Priority determines the execution order of test methods. Lower priority values execute first.

```java
@Test(priority = 1)
public void loginTest() {
    System.out.println("Login Test");
}

@Test(priority = 2)
public void dashboardTest() {
    System.out.println("Dashboard Test");
}
```

**2. dependsOnMethods**

It makes one test method dependent on another test method. The dependent test executes only if the required method passes.

```java
@Test
public void loginTest() {
    System.out.println("Login Test");
}

@Test(dependsOnMethods = {"loginTest"})
public void dashboardTest() {
    System.out.println("Dashboard Test");
}
```

**3. invocationCount**

It specifies how many times a test method should execute.

```java
@Test(invocationCount = 3)
public void searchTest() {
    System.out.println("Search Test");
}
```

**Explanation:**

- `priority` controls test execution order.
- `dependsOnMethods` establishes dependencies between test methods.
- `invocationCount` repeats a test method a specified number of times.

## Task 30: Explain how parallel execution works in TestNG.

Parallel execution allows multiple test methods, classes, or tests to run simultaneously. It helps reduce the total execution time when running large test suites.

We can enable parallel execution using the `testng.xml` configuration file.

**testng.xml:**

```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">

<suite name="ParallelTestSuite" parallel="methods" thread-count="2">

    <test name="LoginTests">
        <classes>
            <class name="com.employee.tests.LoginTest"/>
            <class name="com.employee.tests.DashboardTest"/>
        </classes>
    </test>

</suite>
```

**Explanation:**

- `parallel="methods"` allows test methods to execute simultaneously.
- `thread-count="2"` allows two threads to run at the same time.
- TestNG manages the execution of tests using multiple threads.
- Parallel execution saves time when running multiple independent tests.

**Note:** The class names and package names in the XML file are examples. Replace them with the actual names in your project.

## Conclusion

TestNG provides useful features for managing Selenium automation testing. `@DataProvider` helps perform data-driven testing, annotations control test execution, and attributes such as priority, dependsOnMethods, and invocationCount manage test order and repetition. Parallel execution helps run multiple tests simultaneously and reduces execution time.
