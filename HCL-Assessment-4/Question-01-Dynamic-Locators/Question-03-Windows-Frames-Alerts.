# Question 3: Windows, Frames, and Alerts

## Scenario

A web application contains multiple browser windows, embedded frames, and JavaScript alerts. Selenium automation must handle these browser interactions correctly.

### Task 11: Explain how to handle multiple browser windows in Selenium.

Selenium uses window handles to identify and switch between multiple browser windows or tabs.

- `getWindowHandle()` returns the current window handle.
- `getWindowHandles()` returns all available window handles.
- `switchTo().window()` switches to the selected window.

**Example:**

```java
String parentWindow = driver.getWindowHandle();

Set<String> windows = driver.getWindowHandles();

for (String window : windows) {
    if (!window.equals(parentWindow)) {
        driver.switchTo().window(window);
        System.out.println("Switched to child window");
    }
}
```

### Task 12: Write Selenium code to switch between parent and child windows.

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

import java.util.Set;

public class WindowHandling {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        try {
            driver.get("https://example.com");

            String parentWindow = driver.getWindowHandle();

            // Perform an action that opens a new window here

            Set<String> windows = driver.getWindowHandles();

            for (String window : windows) {
                if (!window.equals(parentWindow)) {

                    driver.switchTo().window(window);

                    System.out.println("Child Window: "
                            + driver.getTitle());

                    driver.close();
                }
            }

            driver.switchTo().window(parentWindow);

            System.out.println("Returned to Parent Window");

        } finally {
            driver.quit();
        }
    }
}
```

### Task 13: Explain how to handle frames in Selenium.

Frames are used to display another HTML document inside a webpage. Selenium must switch to the frame before interacting with its elements.

Selenium provides three ways to switch to frames:

1. Using frame index.
2. Using frame name or ID.
3. Using WebElement.

**Examples:**

```java
// Switch using index
driver.switchTo().frame(0);

// Switch using name or ID
driver.switchTo().frame("frameName");

// Switch using WebElement
WebElement frame = driver.findElement(By.id("frameId"));
driver.switchTo().frame(frame);

// Return to main webpage
driver.switchTo().defaultContent();
```

### Task 14: Write Selenium code to handle JavaScript alerts.

Selenium handles JavaScript alerts using the `Alert` interface.

There are three important methods:

- `accept()` - Clicks OK.
- `dismiss()` - Clicks Cancel.
- `sendKeys()` - Enters text into a prompt alert.

**Example:**

```java
import org.openqa.selenium.Alert;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class AlertHandling {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        try {
            driver.get("https://example.com");

            // Perform an action that opens an alert here

            Alert alert = driver.switchTo().alert();

            System.out.println("Alert Message: "
                    + alert.getText());

            alert.accept();

            System.out.println("Alert handled successfully.");

        } finally {
            driver.quit();
        }
    }
}
```

### Task 15: Explain the difference between accept() and dismiss() in alert handling.

| accept() | dismiss() |
|---|---|
| Clicks the OK button. | Clicks the Cancel button. |
| Accepts the alert. | Rejects or closes the alert. |
| Used to confirm an action. | Used to cancel an action. |

**Example:**

```java
Alert alert = driver.switchTo().alert();

// Accept alert
alert.accept();

// Dismiss alert
alert.dismiss();
```

## Conclusion

Selenium provides window handles, frame switching, and the Alert interface to handle different browser interactions. These methods help automate applications containing multiple windows, embedded frames, and JavaScript alerts.
