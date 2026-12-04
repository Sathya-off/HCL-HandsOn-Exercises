# Question 2: Synchronization and Wait Mechanisms

## Scenario

A web application loads certain elements dynamically. Selenium sometimes tries to interact with elements before they are fully loaded, resulting in synchronization issues.

### Task 6: Explain why synchronization issues occur in Selenium.

Synchronization issues occur when Selenium executes a command before the web element is completely loaded or available on the webpage.

This can happen because of:
- Slow network connections.
- Dynamic content loading.
- JavaScript execution delays.
- AJAX requests.
- Elements appearing after user interactions.

These issues may result in exceptions such as `NoSuchElementException` and `ElementNotInteractableException`.

### Task 7: Explain the difference between Implicit Wait and Explicit Wait.

| Implicit Wait | Explicit Wait |
|---|---|
| Applies globally to all element searches. | Applies to a specific element or condition. |
| Waits until the element is found or timeout occurs. | Waits for a specified condition. |
| Configured using `implicitlyWait()`. | Configured using `WebDriverWait`. |
| Less flexible. | More flexible and recommended for dynamic elements. |

**Implicit Wait:**

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));
```

**Explicit Wait:**

```java
WebDriverWait wait = new WebDriverWait(
    driver, Duration.ofSeconds(10)
);

wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("submit")
    )
);
```

### Task 8: Write Selenium code using Explicit Wait to handle a dynamically loaded element.

```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

import java.time.Duration;

public class ExplicitWaitExample {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        try {
            driver.manage().window().maximize();

            driver.get("https://example.com");

            WebDriverWait wait = new WebDriverWait(
                driver, Duration.ofSeconds(15)
            );

            WebElement element = wait.until(
                ExpectedConditions.visibilityOfElementLocated(
                    By.id("dynamicElement")
                )
            );

            System.out.println("Element is visible.");

        } catch (Exception e) {

            System.out.println("Error: " + e.getMessage());

        } finally {

            driver.quit();
        }
    }
}
```

### Task 9: Explain the purpose of Fluent Wait.

Fluent Wait is used to wait for a particular condition while checking it repeatedly at specified intervals.

It allows us to:
- Set the maximum waiting time.
- Specify the polling interval.
- Ignore selected exceptions while waiting.

**Example:**

```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.FluentWait;

import java.time.Duration;

FluentWait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofSeconds(2))
    .ignoring(
        org.openqa.selenium.NoSuchElementException.class
    );

WebElement element = wait.until(
    driver -> driver.findElement(By.id("dynamicElement"))
);
```

### Task 10: Explain why Thread.sleep() is not recommended in Selenium automation.

`Thread.sleep()` pauses the execution for a fixed amount of time, even if the element becomes available earlier.

Disadvantages:
1. Increases test execution time.
2. Makes automation scripts slower.
3. Does not check whether an element is available.
4. May still fail if the page takes longer than the specified time.
5. Reduces test efficiency.

**Better approach:** Use Explicit Wait because it waits only until the required condition is satisfied or the timeout is reached.

## Conclusion

Synchronization is important in Selenium automation because web elements may load at different times. Using Explicit Wait and Fluent Wait helps handle dynamic elements and improves test stability and reliability.
