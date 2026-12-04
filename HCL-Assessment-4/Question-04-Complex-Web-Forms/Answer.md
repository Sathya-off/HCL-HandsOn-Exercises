# Question 4: Automating Complex Web Forms and User Interactions

## Scenario

A college admission portal contains a registration form with Student Name, Gender, Department, Skills, Certificate Upload, and Submit fields. Selenium automation must handle all these elements correctly. The department dropdown loads dynamically, and some checkboxes become enabled only after selecting a particular department.

### Task 16: Identify suitable Selenium methods for handling each form element.

Selenium provides different methods to interact with web form elements.

| Form Element | Selenium Method | Purpose |
|---|---|---|
| Text Box | `sendKeys()` | Enter text |
| Radio Button | `click()` | Select an option |
| Dropdown | `Select` class | Select an option |
| Checkboxes | `click()` | Select or deselect |
| File Upload | `sendKeys()` | Upload a file |
| Submit Button | `click()` | Submit the form |

### Task 17: Explain how the Select class handles single-select and multi-select dropdowns.

The Selenium `Select` class is used to handle HTML dropdown elements.

**Single-select dropdown:**

Only one option can be selected at a time.

**Example:**
```java
Select department = new Select(driver.findElement(By.id("department")));

department.selectByVisibleText("Computer Science");
```

**Multi-select dropdown:**

Multiple options can be selected at the same time.

**Example:**
```java
Select skills = new Select(driver.findElement(By.id("skills")));

skills.selectByVisibleText("Java");
skills.selectByVisibleText("Python");
```

Important methods:

- `selectByVisibleText()` - Selects an option using its visible text.
- `selectByValue()` - Selects an option using its value.
- `selectByIndex()` - Selects an option using its index.
- `isMultiple()` - Checks whether multiple selections are allowed.
- `deselectAll()` - Deselects all selected options.

### Task 18: How will you automate dynamically enabled checkboxes?

Some checkboxes become enabled only after selecting a particular department.

We can use an explicit wait to wait until the checkbox becomes clickable.

**Example:**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement checkbox = wait.until(
    ExpectedConditions.elementToBeClickable(By.id("javaSkill"))
);

if (!checkbox.isSelected()) {
    checkbox.click();
}
```

This ensures that Selenium interacts with the checkbox only after it becomes enabled and clickable.

### Task 19: How will you upload a certificate using Selenium?

Selenium supports file uploads using the `sendKeys()` method.

We need to provide the complete file path to the file upload element.

**Example:**
```java
WebElement upload = driver.findElement(By.id("certificate"));

upload.sendKeys("C:\\Users\\Sathya\\Documents\\certificate.pdf");
```

**Note:** The file input should be an HTML `input` element with `type="file"`.

### Task 20: Write a Java Selenium script to automate the registration process with suitable validation.

**Java Program: RegistrationFormTest.java**

```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.Select;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.openqa.selenium.support.ui.ExpectedConditions;

import java.time.Duration;

public class RegistrationFormTest {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        WebDriverWait wait = new WebDriverWait(
            driver, Duration.ofSeconds(10)
        );

        try {
            driver.manage().window().maximize();

            driver.get("https://example.com/registration");

            // Enter student name
            driver.findElement(By.id("studentName"))
                  .sendKeys("Sathya");

            // Select gender
            driver.findElement(By.id("female")).click();

            // Select department
            WebElement departmentElement = wait.until(
                ExpectedConditions.visibilityOfElementLocated(
                    By.id("department")
                )
            );

            Select department = new Select(departmentElement);
            department.selectByVisibleText("Computer Science");

            // Select dynamically enabled checkbox
            WebElement javaCheckbox = wait.until(
                ExpectedConditions.elementToBeClickable(
                    By.id("javaSkill")
                )
            );

            if (!javaCheckbox.isSelected()) {
                javaCheckbox.click();
            }

            // Upload certificate
            driver.findElement(By.id("certificate"))
                  .sendKeys(
                      "C:\\Users\\Sathya\\Documents\\certificate.pdf"
                  );

            // Submit registration
            driver.findElement(By.id("submit")).click();

            // Validate successful registration
            WebElement message = wait.until(
                ExpectedConditions.visibilityOfElementLocated(
                    By.id("successMessage")
                )
            );

            if (message.isDisplayed()) {
                System.out.println("Registration Successful!");
            } else {
                System.out.println("Registration Failed!");
            }

        } catch (Exception e) {

            System.out.println("Test Failed: " + e.getMessage());

        } finally {

            driver.quit();
        }
    }
}
```

**Expected Output:**
```text
Registration Successful!
```

*Note: The URL, element IDs, department name, and certificate path are sample values. Replace them with the actual values from the admission portal before execution.*

## Conclusion

Selenium provides different methods to automate web forms, including text boxes, radio buttons, dropdowns, checkboxes, and file uploads. Explicit waits help handle dynamically enabled elements. These methods make the registration process easier to automate and validate.
