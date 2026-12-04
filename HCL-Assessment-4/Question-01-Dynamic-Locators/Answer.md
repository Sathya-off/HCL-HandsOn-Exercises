# Question 1: Dynamic Web Element Identification and Locator Strategy

## Scenario

An e-commerce application has a Login button whose ID changes dynamically whenever the application is refreshed.

**Examples:**
- First execution: `login_btn_123`
- Second execution: `login_btn_456`
- Third execution: `login_btn_789`

The automation script fails because it uses a fixed ID locator.

### Task 1: Identify why the existing Selenium script fails.

The existing script fails because it uses a fixed ID to locate the Login button. Since the application generates a different ID whenever the page is refreshed, Selenium cannot find the element using the previous ID.

This results in a `NoSuchElementException`.

### Task 2: Design a dynamic XPath or CSS Selector.

**Dynamic XPath:**

```java
//button[starts-with(@id,'login_btn_')]
```

**CSS Selector:**

```java
button[id^='login_btn_']
```

Both locators identify a button whose ID starts with `login_btn_`, even when the remaining numbers change.

### Task 3: Explain the difference between Absolute XPath and Relative XPath.

| Absolute XPath | Relative XPath |
|---|---|
| Starts from the root of the HTML document. | Can locate an element from anywhere in the document. |
| Uses the complete element path. | Uses attributes, tags, and relationships. |
| More difficult to maintain. | Easier to maintain. |
| Breaks easily when the page structure changes. | More flexible when the page structure changes. |

**Absolute XPath example:**

```java
/html/body/div[1]/div[2]/button
```

**Relative XPath example:**

```java
//button[starts-with(@id,'login_btn_')]
```

Relative XPath is generally preferred because it is more flexible and maintainable.

### Task 4: Suggest an appropriate locator strategy to improve script stability.

To improve script stability:

1. Prefer unique and stable IDs whenever available.
2. Use `data-testid` attributes if the application provides them.
3. Use dynamic XPath with `starts-with()` or `contains()` when IDs change predictably.
4. Use CSS selectors for simple and efficient element identification.
5. Avoid absolute XPath and unnecessary index-based locators.
6. Use Explicit Wait to ensure the element is available and clickable before interacting with it.

**Recommended locator:**

```java
By loginButton = By.cssSelector("button[id^='login_btn_']");
```

### Task 5: Write a Java Selenium code snippet to locate and click the Login button.

**File name:** `DynamicLogin.java`

```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

import java.time.Duration;

public class DynamicLogin {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        try {
            driver.manage().window().maximize();

            driver.get("https://example.com");

            // Dynamic CSS Selector
            By loginButton = By.cssSelector(
                "button[id^='login_btn_']"
            );

            // Explicit Wait
            WebDriverWait wait = new WebDriverWait(
                driver, Duration.ofSeconds(10)
            );

            // Wait until the Login button is clickable
            WebElement login = wait.until(
                ExpectedConditions.elementToBeClickable(loginButton)
            );

            // Click the Login button
            login.click();

            System.out.println("Login button clicked successfully.");

        } catch (Exception e) {

            System.out.println("Error: " + e.getMessage());

        } finally {

            driver.quit();
        }
    }
}
```

**Note:** Replace `https://example.com` with the actual application URL before execution. The CSS selector assumes the Login element is a `<button>` with an ID beginning with `login_btn_`.

## Conclusion

Dynamic XPath and CSS selectors help identify web elements even when their IDs change. Using stable locators and Explicit Wait improves Selenium script reliability and reduces element identification failures.
