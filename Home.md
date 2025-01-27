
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