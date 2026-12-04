# Question 5: Automating Dynamic Web Tables

## Scenario

An online banking application displays customer transaction details in a dynamic web table. The table contains the following columns:

- Customer ID
- Customer Name
- Transaction ID
- Amount
- Status

Sample table:

| Customer ID | Customer Name | Transaction ID | Amount | Status |
|---|---|---|---|---|
| C101 | Arun | T1001 | 5000 | Success |
| C102 | Priya | T1002 | 3000 | Pending |
| C103 | Kumar | T1003 | 7500 | Success |

The number of rows may change whenever new transactions are added. Selenium must identify rows and columns dynamically and validate transaction details.

## Task 21: Identify the total number of rows and columns dynamically.

We can use `findElements()` to identify all rows and columns in a web table.

**Java Code:**

```java
List<WebElement> rows = driver.findElements(
    By.xpath("//table[@id='transactionsTable']/tbody/tr")
);

List<WebElement> columns = driver.findElements(
    By.xpath("//table[@id='transactionsTable']/thead/tr/th")
);

System.out.println("Total Rows: " + rows.size());
System.out.println("Total Columns: " + columns.size());
```

**Explanation:**

- `findElements()` identifies multiple web elements.
- `rows.size()` returns the total number of rows.
- `columns.size()` returns the total number of columns.
- The count is retrieved dynamically without hardcoding the number of rows.

## Task 22: Write an XPath expression to identify the row containing Customer ID C102.

We can use XPath to locate the table row by matching the Customer ID.

**XPath:**

```java
//tr[td[normalize-space()='C102']]
```

**Java Code:**

```java
WebElement customerRow = driver.findElement(
    By.xpath("//tr[td[normalize-space()='C102']]")
);

System.out.println("Customer C102 row identified successfully");
```

**Explanation:**

- `//tr` selects table rows.
- `td` identifies table cells.
- `normalize-space()` removes extra spaces before matching.
- The expression identifies the row containing Customer ID C102.

## Task 23: Retrieve transaction amount and status for the identified customer.

After identifying the customer row, we can retrieve the Amount and Status using the column positions.

**Java Code:**

```java
WebElement customerRow = driver.findElement(
    By.xpath("//tr[td[normalize-space()='C102']]")
);

String amount = customerRow.findElement(
    By.xpath("./td[4]")
).getText();

String status = customerRow.findElement(
    By.xpath("./td[5]")
).getText();

System.out.println("Transaction Amount: " + amount);
System.out.println("Transaction Status: " + status);
```

**Explanation:**

- `./td[4]` retrieves the Amount column.
- `./td[5]` retrieves the Status column.
- `getText()` retrieves the visible text from each cell.

**Expected Output:**

```text
Transaction Amount: 3000
Transaction Status: Pending
```

## Task 24: Explain how to traverse rows and columns dynamically.

We can use nested loops to traverse all rows and columns in a web table.

**Java Code:**

```java
List<WebElement> rows = driver.findElements(
    By.xpath("//table[@id='transactionsTable']/tbody/tr")
);

for (WebElement row : rows) {

    List<WebElement> cells = row.findElements(By.tagName("td"));

    for (WebElement cell : cells) {
        System.out.print(cell.getText() + " ");
    }

    System.out.println();
}
```

**Explanation:**

- The outer loop iterates through each table row.
- The inner loop iterates through each cell in that row.
- `getText()` retrieves the data from each cell.
- This method works even when new rows are added dynamically.

## Task 25: Design a validation mechanism to verify transaction status is Success.

We can use TestNG assertions to verify whether a customer's transaction status is Success.

**Java Code:**

```java
WebElement customerRow = driver.findElement(
    By.xpath("//tr[td[normalize-space()='C101']]")
);

String status = customerRow.findElement(
    By.xpath("./td[5]")
).getText();

Assert.assertEquals(status, "Success");

System.out.println("Transaction status validated successfully");
```

**Explanation:**

- First, identify the customer row.
- Retrieve the transaction status from the fifth column.
- Use `Assert.assertEquals()` to compare the actual status with the expected status.
- If both values match, the test passes. Otherwise, the test fails.

## Complete Java Selenium Script

```java
import java.util.List;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;
import org.testng.annotations.Test;

public class DynamicWebTableTest {

    @Test
    public void verifyTransactionDetails() {

        WebDriver driver = new ChromeDriver();

        try {

            driver.manage().window().maximize();

            driver.get("https://example.com/transactions");

            // Identify rows and columns
            List<WebElement> rows = driver.findElements(
                By.xpath("//table[@id='transactionsTable']/tbody/tr")
            );

            List<WebElement> columns = driver.findElements(
                By.xpath("//table[@id='transactionsTable']/thead/tr/th")
            );

            System.out.println("Total Rows: " + rows.size());
            System.out.println("Total Columns: " + columns.size());

            // Identify customer C102
            WebElement customerRow = driver.findElement(
                By.xpath("//tr[td[normalize-space()='C102']]")
            );

            // Retrieve transaction details
            String amount = customerRow.findElement(
                By.xpath("./td[4]")
            ).getText();

            String status = customerRow.findElement(
                By.xpath("./td[5]")
            ).getText();

            System.out.println("Transaction Amount: " + amount);
            System.out.println("Transaction Status: " + status);

            // Traverse all rows and columns
            for (WebElement row : rows) {

                List<WebElement> cells = row.findElements(
                    By.tagName("td")
                );

                for (WebElement cell : cells) {
                    System.out.print(cell.getText() + " ");
                }

                System.out.println();
            }

            // Validate transaction status
            WebElement successRow = driver.findElement(
                By.xpath("//tr[td[normalize-space()='C101']]")
            );

            String actualStatus = successRow.findElement(
                By.xpath("./td[5]")
            ).getText();

            Assert.assertEquals(actualStatus, "Success");

            System.out.println("Transaction status validated successfully");

        } finally {

            driver.quit();
        }
    }
}
```

**Note:** The URL and table ID used in this script are sample values. Replace them with the actual application URL and table locator.

## Conclusion

Dynamic web tables can be automated using Selenium's `findElements()`, XPath, and nested loops. We can identify rows and columns, retrieve customer transaction details, and validate transaction status using TestNG assertions. These methods help automate web tables even when the number of records changes dynamically.
