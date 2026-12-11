## Frontend Development & Software Testing Intern

## 1. Overview of Software Testing

Software testing is the process of verifying that an application works correctly and meets its requirements.

### Main Types of Testing

| Testing Type        | Description                                                   |
| ------------------- | ------------------------------------------------------------- |
| Unit Testing        | Tests individual functions or components.                     |
| Integration Testing | Tests whether different modules work together.                |
| API Testing         | Tests communication between frontend and backend.             |
| Functional Testing  | Verifies that application features work as expected.          |
| UI Testing          | Tests the user interface and user interactions.               |
| Regression Testing  | Ensures that existing features still work after code changes. |
| Performance Testing | Measures application speed and responsiveness.                |
| Automation Testing  | Uses scripts to execute tests automatically.                  |

---

# 2. JUnit – Java Unit Testing

### 2.1 What is JUnit?

JUnit is a popular unit testing framework for Java applications.

It is commonly used to test business logic, service classes, and backend functionality in Java and Spring Boot applications.

**Example use cases:**

- Testing production order calculations.
    
- Testing product quality calculations.
    
- Testing user authentication logic.
    
- Testing business rules.
    
- Testing service methods.
    

### 2.2 Important JUnit Annotations

|Annotation|Description|
|---|---|
|`@Test`|Marks a method as a test method.|
|`@BeforeEach`|Runs before each test method.|
|`@AfterEach`|Runs after each test method.|
|`@BeforeAll`|Runs once before all tests.|
|`@AfterAll`|Runs once after all tests.|
|`@ParameterizedTest`|Runs a test with multiple input values.|
|`@Disabled`|Disables a test temporarily.|

### 2.3 Assertions

Assertions are used to verify whether the actual result matches the expected result.

|Assertion|Purpose|
|---|---|
|`assertEquals()`|Checks whether two values are equal.|
|`assertNotEquals()`|Checks whether two values are different.|
|`assertTrue()`|Checks whether a condition is true.|
|`assertFalse()`|Checks whether a condition is false.|
|`assertNull()`|Checks whether a value is null.|
|`assertNotNull()`|Checks whether a value is not null.|
|`assertThrows()`|Checks whether an exception is thrown.|

### 2.4 Practical Example

```
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class QualityService {

    public double calculateRate(int qualified, int total) {
        return (double) qualified / total * 100;
    }
}

class QualityServiceTest {

    @Test
    void shouldCalculateQualityRate() {
        QualityService service = new QualityService();

        double result = service.calculateRate(950, 1000);

        assertEquals(95.0, result, 0.001);
    }
}
```

**Key concepts to understand:**

- Unit Testing
    
- Test Cases
    
- Assertions
    
- Test Fixtures
    
- Parameterized Testing
    
- Mocking and Mockito
    
- Test Coverage
    

---

# 3. Selenium – Browser Automation Testing

### 3.1 What is Selenium?

Selenium is an open-source browser automation framework.

It allows testers to simulate real user interactions with web applications.

Selenium WebDriver controls browsers such as Chrome, Firefox, and Edge.

**Example use cases:**

- Automatically testing login functionality.
    
- Clicking buttons and navigating between pages.
    
- Filling out forms.
    
- Searching for production orders.
    
- Verifying displayed information.
    
- Testing web application workflows.
    

### 3.2 Selenium Architecture

1. Test Script: Contains automated test instructions.
    
2. WebDriver: Communicates with the browser.
    
3. Browser: Executes user interactions.
    
4. Test Assertions: Verify expected results.
    

### 3.3 Important Selenium Concepts

|Concept|Description|
|---|---|
|WebDriver|Controls the browser.|
|WebElement|Represents an HTML element.|
|Locator|Identifies an element on a webpage.|
|XPath|Locates elements using XML/HTML paths.|
|CSS Selector|Locates elements using CSS selectors.|
|click()|Clicks an element.|
|sendKeys()|Enters text into an input field.|
|getText()|Retrieves visible text.|
|getAttribute()|Retrieves an HTML attribute.|
|WebDriverWait|Waits for specific conditions.|
|Screenshot|Captures the browser screen.|

### 3.4 Element Locators

Common locator strategies:

```
By.id("username");

By.name("password");

By.className("login-button");

By.tagName("button");

By.cssSelector("#login-button");

By.xpath("//button[@type='submit']");
```

### 3.5 Practical Example

```
WebDriver driver = new ChromeDriver();

driver.get("http://localhost:3000/login");

driver.findElement(By.id("username"))
      .sendKeys("test_user");

driver.findElement(By.id("password"))
      .sendKeys("test123");

driver.findElement(By.id("login-button"))
      .click();

assertTrue(
    driver.getCurrentUrl().contains("dashboard")
);

driver.quit();
```

### 3.6 Important Testing Concepts

- Browser Automation
    
- Element Identification
    
- Explicit Waits
    
- Implicit Waits
    
- Assertions
    
- Test Execution
    
- Cross-browser Testing
    
- Screenshot Capture
    
- Test Reports
    

---

# 4. JSUnit – JavaScript Unit Testing

### 4.1 What is JSUnit?

JSUnit is an older JavaScript unit testing framework.

It was designed to test JavaScript functions and application logic.

It is useful to understand the general concept of JavaScript unit testing, although modern projects commonly use Jest, Vitest, or Jasmine.

### 4.2 What Should Be Tested?

- JavaScript functions.
    
- Data transformation.
    
- Input validation.
    
- Calculation logic.
    
- Conditional statements.
    
- Error handling.
    

### 4.3 Example

JavaScript function:

```
function calculateTotal(price, quantity) {
    return price * quantity;
}
```

Expected behavior:

```
calculateTotal(10, 5);
```

Expected result:

```
50
```

The test verifies that the function produces the correct result.

**Important concepts:**

- Test Suite
    
- Test Case
    
- Assertions
    
- Expected Results
    
- Actual Results
    
- Test Execution
    

---

# 5. Jasmine – JavaScript Behavior-Driven Testing

### 5.1 What is Jasmine?

Jasmine is a behavior-driven development (BDD) testing framework for JavaScript.

It allows developers to write readable tests that describe how an application should behave.

### 5.2 Important Jasmine Functions

|Function|Description|
|---|---|
|`describe()`|Groups related test cases.|
|`it()`|Defines an individual test case.|
|`expect()`|Defines the expected result.|
|`toBe()`|Checks strict equality.|
|`toEqual()`|Checks value or object equality.|
|`toContain()`|Checks whether a collection contains a value.|
|`beforeEach()`|Runs before each test.|
|`afterEach()`|Runs after each test.|
|`spyOn()`|Monitors or replaces a function.|

### 5.3 Practical Example

```
function calculateTotal(price, quantity) {
    return price * quantity;
}

describe("Production Order", () => {

    it("should calculate the total quantity", () => {

        const result = calculateTotal(10, 5);

        expect(result).toBe(50);

    });

});
```

### 5.4 Important Concepts

- Behavior-Driven Development (BDD)
    
- Test Suites
    
- Test Specifications
    
- Matchers
    
- Spies
    
- Mock Functions
    
- Asynchronous Testing
    
- Setup and Teardown
    

---

# 6. Postman – API Testing

### 6.1 What is Postman?

Postman is a tool for testing APIs and HTTP requests.

It allows developers and testers to send requests to backend services and inspect the responses without using the frontend application.

### 6.2 HTTP Methods

|Method|Purpose|
|---|---|
|GET|Retrieve data.|
|POST|Create new data.|
|PUT|Update existing data.|
|PATCH|Partially update data.|
|DELETE|Remove data.|

### 6.3 Important HTTP Status Codes

|Status Code|Meaning|
|---|---|
|200|OK|
|201|Created|
|204|No Content|
|400|Bad Request|
|401|Unauthorized|
|403|Forbidden|
|404|Not Found|
|500|Internal Server Error|

### 6.4 Important Postman Concepts

|Concept|Description|
|---|---|
|Request URL|API endpoint address.|
|Headers|Additional request information.|
|Params|URL query parameters.|
|Body|Data sent to the backend.|
|Authorization|Authentication information.|
|JSON|Common API data format.|
|Response|Data returned by the server.|
|Environment|Stores reusable variables.|
|Collection|Groups related API requests.|
|Assertions|Verifies API responses.|

### 6.5 Practical Example

GET request:

```
GET http://localhost:8080/api/orders
```

Example JSON response:

```
{
    "code": 200,
    "message": "success",
    "data": {
        "orderId": 1001,
        "product": "LCD Panel",
        "quantity": 5000,
        "status": "IN_PROGRESS"
    }
}
```

### 6.6 What Should Be Verified?

- HTTP status code.
    
- Response body.
    
- Response data types.
    
- Required fields.
    
- Error messages.
    
- Authentication.
    
- Response time.
    
- Data consistency.
    

---

# 7. SQL – Database Validation

### 7.1 What is Database Validation?

Database validation verifies whether data is correctly stored, updated, retrieved, and deleted in a database.

It is often performed together with API testing.

### 7.2 Important SQL Commands

|SQL Command|Purpose|
|---|---|
|SELECT|Retrieve data.|
|INSERT|Insert new records.|
|UPDATE|Modify existing records.|
|DELETE|Delete records.|
|WHERE|Filter records.|
|ORDER BY|Sort records.|
|GROUP BY|Group records.|
|JOIN|Combine multiple tables.|
|COUNT()|Count records.|

### 7.3 Practical Examples

Retrieve all production orders:

```
SELECT * FROM production_orders;
```

Find a specific order:

```
SELECT *
FROM production_orders
WHERE order_id = 1001;
```

Count production orders:

```
SELECT COUNT(*)
FROM production_orders;
```

Group orders by product:

```
SELECT product, COUNT(*)
FROM production_orders
GROUP BY product;
```

### 7.4 Data Validation Workflow

1. Send a POST request using Postman.
    
2. Verify that the API returns a successful response.
    
3. Query the database using SQL.
    
4. Check whether the record was stored correctly.
    
5. Send a GET request to retrieve the record.
    
6. Compare the API response with the database record.
    

---

# 8. Playwright – Modern Browser Automation

### 8.1 What is Playwright?

Playwright is a modern browser automation and end-to-end testing framework developed by Microsoft.

It supports Chromium, Firefox, and WebKit.

It is particularly useful for testing modern web applications built with Vue, React, and Angular.

### 8.2 Important Playwright Concepts

|Concept|Description|
|---|---|
|Browser|Browser instance.|
|Page|Represents a browser tab.|
|Locator|Identifies page elements.|
|Test Runner|Executes automated tests.|
|Expect|Verifies expected results.|
|Auto-waiting|Automatically waits for elements and conditions.|
|Screenshot|Captures screenshots.|
|HTML Report|Generates test reports.|
|API Testing|Sends HTTP requests within tests.|

### 8.3 Practical Example

```
import { test, expect } from '@playwright/test';

test('User login test', async ({ page }) => {

    await page.goto('http://localhost:3000/login');

    await page.locator('#username')
        .fill('test_user');

    await page.locator('#password')
        .fill('test123');

    await page.locator('#login-button')
        .click();

    await expect(page)
        .toHaveURL(/dashboard/);

});
```

### 8.4 Important Skills

- Browser Automation
    
- Page Navigation
    
- Element Locators
    
- User Interaction
    
- Assertions
    
- Auto-waiting
    
- API Testing
    
- Screenshot Capture
    
- Cross-browser Testing
    
- End-to-End Testing
    

---

# 9. Comparison of Testing Tools

|Tool|Main Purpose|Programming Language|
|---|---|---|
|JUnit|Java unit testing|Java|
|Selenium|Browser automation|Java, Python, JavaScript, etc.|
|JSUnit|JavaScript unit testing|JavaScript|
|Jasmine|JavaScript unit testing|JavaScript|
|Postman|API testing|GUI / JavaScript scripts|
|SQL|Database validation|SQL|
|Playwright|Browser and end-to-end testing|JavaScript, TypeScript, Python, etc.|
|Vitest|Modern JavaScript unit testing|JavaScript / TypeScript|

---

# 10. Typical Software Testing Workflow

Example: Testing a Smart Manufacturing Management System.

1. **Frontend Development:** Build production management pages using Vue 3.
    
2. **Unit Testing:** Test JavaScript functions using Jasmine or Vitest.
    
3. **Backend Testing:** Test Java service methods using JUnit.
    
4. **API Testing:** Verify REST API endpoints using Postman.
    
5. **Database Validation:** Check stored records using SQL.
    
6. **UI Automation:** Simulate user interactions using Selenium or Playwright.
    
7. **Bug Reporting:** Document unexpected behavior.
    
8. **Regression Testing:** Re-run tests after bug fixes.
    
9. **Test Reporting:** Summarize test results and application quality.
    

---

# 11. Essential Technical Vocabulary

|English|Meaning|
|---|---|
|Unit Test|单元测试|
|Integration Test|集成测试|
|Test Case|测试用例|
|Test Suite|测试套件|
|Test Scenario|测试场景|
|Assertion|断言|
|Mocking|模拟依赖|
|Test Coverage|测试覆盖率|
|Regression Testing|回归测试|
|Functional Testing|功能测试|
|Automation Testing|自动化测试|
|End-to-End Testing|端到端测试|
|API Endpoint|API 接口地址|
|Request Payload|请求数据|
|Response Body|响应主体|
|Bug Report|缺陷报告|
|Expected Result|预期结果|
|Actual Result|实际结果|
|Debugging|调试|
|Test Execution|测试执行|

---

# 12. Recommended Learning Priority

For a Frontend Development & Software Testing Internship:

1. **Postman:** Learn API requests, responses, and assertions.
    
2. **Playwright:** Learn browser automation and end-to-end testing.
    
3. **Vitest / Jasmine:** Learn JavaScript unit testing.
    
4. **SQL:** Learn basic database queries and data validation.
    
5. **JUnit 5:** Understand Java backend unit testing.
    
6. **Selenium:** Learn basic WebDriver operations.
    
7. **JSUnit:** Understand its historical role and basic concepts.
    

**Learning Objective:** Be able to develop frontend features, test API integrations, validate database records, write basic unit tests, and automate common browser workflows.

  

**建议：** 你可以把这份笔记作为 Software Testing 的总目录。接下来最值得深入学习的是 Postman、Playwright 和 JUnit，因为它们分别覆盖 API、前端浏览器和 Java 后端三个重要测试环节。