
---

# Automation Testing Overview (January 27, 2025)

## 1. **Core Java Skills**  
- **Good Knowledge**  
  - Concepts: Sir, GD, Common

## 2. **Selenium & TestNG**  
- **Key Features**:  
  - Reporting  
  - Logging  
  - Screenshot Capturing  
  - CMD/Local PC  
  - CI/CD Integration with Jenkins

---

## **Project Allocation**  
### **Team 1 - Agile/Scrum**  
#### 1. Development Team:  
Roles and Responsibilities:
- Frontend Developer
- Backend Developer
- Full Stack Developer
- Database Engineer
- Infrastructure Engineer
- Designer
- UI/UX Engineer
- System Architect
- Junior Developer
- Senior Developer
- Lead Developer
- Principal Engineer
- VP

#### 2. Automation Engineer (SDET)  
- **Full Stack QA**: Manual + Automation  
  - **Manual Testing**: UI, API, Database  
  - **Automation Testing**: UI, API, Database (Note: We cannot automate everything)

---

## **Testing Types and Tools**

### 1. **Manual Testing**  
- **Tools**:  
  - **Jira**, **Azure**, **Excel** for task tracking  
  - **Postman** for API testing  
  - **SQL Workbench** for SQL query execution

#### Manual Test Distribution:  
- **UI Testing**: 50%  
- **API Testing**: 30%  
- **Database Testing**: 20%  
- **Time**: 1 Day = 8 Hours

### 2. **Automation Testing**  
- **Tools**:  
  - **UI**: Eclipse, Java, Selenium, TestNG  
  - **API**: Eclipse, Java, RestAssured  
  - **Database**: JDBC, HTTP/HTTPS

- **Note**: 100% automation is not always feasible, especially with flaky or unstable tests.

---

## **Job Description (JD) for Automation Engineer**  
- **Primary Role**: Automation Engineer / SDET  
- **Responsibilities**:  
  - **Manual Testing**: Write test cases, execute tests, and report issues.
  - **Automation Testing**: Develop automated test scripts, improve test coverage, and maintain test scripts.

---

## **Challenges in Automation**

### Scenarios that are difficult to automate:
- **Captcha**: Requires backend changes (hard coding).
- **OTP**: OTP via message/email changes constantly (hard to automate).
- **Email Link Verification**: Dynamic email links make it challenging.
- **Banking Card Transactions**: Testing with dummy cards requires backend logic, making it hard to automate.

---

## **Example Test Case:**

### **Test Case 1: Verify Login Functionality**  
- **Objective**: Verify the login functionality with valid username and password.

- **Test Data**:  
  - Username: `TestUser`  
  - Password: `Test@123`

- **Test Steps**:  
  1. Navigate to the login URL  
  2. Enter the username  
  3. Enter the password  
  4. Click the login button

- **Expected Result**:  
  The user should be able to log in successfully with the valid username and password.

---
package tests;

/*
 * Test Case1 - Verify the login functionality with valid username and password
 *
 * Test Data: 
 * - Username: TestUser
 * - Password: Test@123
 *
 * Steps:
 * 1) Navigate to URL 
 * 2) Enter username
 * 3) Enter password
 * 4) Click on the login button
 *
 * Expected Result:
 * - User should log in successfully with valid username and password.
 */

public class TestCase1 {

    public static void main(String[] args) {
        // Start the test and print the title of the test case
        System.out.println("Test Case 1 - Verify the login functionality with valid username and password");

        // Create an instance of the TestCase1 class to execute loginTest
        TestCase1 tc1 = new TestCase1();
        tc1.loginTest();

        // Calling the static logoutTest method directly
        TestCase1.logoutTest();
    }

    /**
     * This method simulates the login process, printing each step to the console.
     * It checks if the login functionality works as expected with a valid username and password.
     */
    public void loginTest() {
        // Simulate the login steps
        System.out.println("1) Navigate to URL");
        System.out.println("2) Enter username");
        System.out.println("3) Enter password");
        System.out.println("4) Click on the login button");

        // Expected result after login
        System.out.println("Expected Result: User should log in successfully with valid username and password");
    }

    /**
     * This static method simulates the logout process.
     * It prints the steps to log out of the application.
     */
    public static void logoutTest() {
        // Simulate the logout process
        System.out.println("5) Click on the logout button");

        // Expected result after logout
        System.out.println("Expected Result: User should log out successfully");
    }
}
---