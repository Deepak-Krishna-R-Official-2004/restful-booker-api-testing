<div align="center">

# 🧪 Restful-Booker API Testing

**End-to-end API testing of a REST API using Postman, Newman and Excel test documentation**

🧪 **30 test cases** &nbsp;|&nbsp; ✅ **22 passed** &nbsp;|&nbsp; ❌ **8 failed** &nbsp;|&nbsp; 🐞 **4 bugs found**

</div>

---

## 📌 Overview

This project tests the [Restful-Booker](https://restful-booker.herokuapp.com) practice API, a booking service with login, create, read, update and delete operations.

It includes a Postman collection with automated tests, **30 documented test cases**, a **bug report with screenshot evidence**, and an **HTML report** generated with Newman.

> [!NOTE]
> Of the 30 test cases designed, **22 passed** and **8 failed**. The failures are **4 real defects** found in the API.

---

## 🎯 What This Project Covers

- ✅ **All five HTTP methods:** GET, POST, PUT, PATCH, DELETE
- 🔐 **Authentication:** token generation and token-protected requests
- ➕ **Positive testing:** valid requests return the correct data
- ➖ **Negative testing:** invalid data, missing data, wrong tokens, non-existent IDs
- 🤖 **Automated assertions:** status codes, response body, data types, response time
- 🐞 **Bug reporting:** severity, priority, steps to reproduce, expected vs actual result, evidence

---

## 🛠️ Tools Used

| Tool | Purpose |
| :--- | :--- |
| 📮 **Postman** | Building requests and writing automated tests in JavaScript |
| ⚙️ **Newman + htmlextra** | Running the collection from the command line and generating the HTML report |
| 📊 **Excel** | Test cases and bug reports |
| 🔀 **Git and GitHub** | Version control and portfolio |
| ⚡ **GitHub Actions** | Runs the collection automatically on every push |

---

## 📁 Project Structure

```
restful-booker-api-testing/
|
|-- postman/
|   |-- Restful-Booker-API-Tests.postman_collection.json
|   +-- Restful-Booker.postman_environment.json
|
|-- test-cases/
|   +-- Restful-Booker-Test-Cases.xlsx
|
|-- reports/
|   +-- newman-report.html
|
|-- screenshots/        (bug evidence screenshots)
|
|-- .github/workflows/
|   +-- api-tests.yml   (runs the tests on GitHub Actions)
|
+-- README.md
```

---

## 📋 Test Case Summary

| Method | Test Cases |
| :---: | :---: |
| 🟢 GET | 7 |
| 🟡 POST | 12 |
| 🔵 PUT | 4 |
| 🔴 DELETE | 4 |
| 🟣 PATCH | 3 |
| **Total** | **30** |

📥 The full list is in [`test-cases/Restful-Booker-Test-Cases.xlsx`](test-cases/Restful-Booker-Test-Cases.xlsx).

The workbook has four sheets:

1. **Test Cases:** ID, endpoint, scenario, preconditions, steps, test data, expected and actual result, status
2. **Bug Reports:** full details of every defect
3. **Summary:** pass and fail counts
4. **How To Use:** guide to the workbook

---

## 🐞 Bugs Found

| Bug ID | Title | Severity | Priority |
| :---: | :--- | :---: | :---: |
| **BUG_001** | Server returns `500 Internal Server Error` when a required field is missing or the request body is empty | 🟠 Medium | P2 |
| **BUG_002** | API accepts invalid booking data: checkout before check-in, wrong date format (stored as corrupted dates), negative price | 🔴 High | P1 |
| **BUG_003** | PUT, PATCH and DELETE on a non-existent booking ID return `405 Method Not Allowed` instead of `404 Not Found` | 🟡 Low | P3 |
| **BUG_004** | Failed login returns `200 OK` with `{"reason":"Bad credentials"}` instead of an error status such as `401` | 🟡 Low | P4 |

📄 Full details, including steps to reproduce, request body, expected and actual result, and impact, are in the **Bug Reports** sheet of the Excel file.

📸 Evidence for every bug is in the [`screenshots`](screenshots) folder:

| Bug | Evidence |
| :---: | :--- |
| BUG_001 | [Missing lastname → 500](screenshots/BUG_001_missing_lastname_500.png) · [Empty body → 500](screenshots/BUG_001_empty_body_500.png) |
| BUG_002 | [Checkout before check-in → 200](screenshots/BUG_002_checkout_before_checkin_200.png) · [Wrong date format → 200](screenshots/BUG_002_wrong_date_format_200.png) · [Negative price → 200](screenshots/BUG_002_negative_price_200.png) |
| BUG_003 | [PUT non-existent ID → 405](screenshots/BUG_003_put_nonexistent_405.png) · [PATCH non-existent ID → 405](screenshots/BUG_003_patch_nonexistent_405.png) |
| BUG_004 | [Wrong password → 200](screenshots/BUG_004_wrong_password_200.png) · [Empty credentials → 200](screenshots/BUG_004_empty_credentials_200.png) · [No password → 200](screenshots/BUG_004_no_password_line_200.png) · [Wrong letter case → 200](screenshots/BUG_004_wrong_lettercase_200.png) |

**Example: BUG_001, a missing `lastname` returns 500**

![BUG_001 missing lastname returns 500](screenshots/BUG_001_missing_lastname_500.png)

---

## 🔍 Other API Behaviours Noted

- `GET /ping` returns `201 Created` instead of `200 OK`
- A successful `DELETE` returns `201 Created`
- `POST /booking` wraps the result in a `booking` object, while PUT and PATCH return the booking fields directly

---

## 🚀 How to Run the Tests

> [!IMPORTANT]
> **Prerequisite:** [Node.js](https://nodejs.org) must be installed.

**1️⃣ Clone the repository**

```bash
git clone https://github.com/Deepak-Krishna-R-Official-2004/restful-booker-api-testing.git
cd restful-booker-api-testing
```

**2️⃣ Install Newman and the HTML reporter**

```bash
npm install -g newman newman-reporter-htmlextra
```

**3️⃣ Run the collection**

```bash
newman run postman/Restful-Booker-API-Tests.postman_collection.json -e postman/Restful-Booker.postman_environment.json -r cli,htmlextra --reporter-htmlextra-export reports/newman-report.html --reporter-htmlextra-title "Restful-Booker API Test Report"
```

**4️⃣ Open the report**

Open `reports/newman-report.html` in your browser.

**Run it on GitHub:** the tests also run automatically with **GitHub Actions** on every push. Open the **Actions** tab, pick the latest *API Tests* run and download the `newman-report` file.

**Prefer Postman?** Import both files from the `postman` folder, select the **Restful-Booker Environment**, and run the collection.

> [!WARNING]
> **Expected result:** the run shows **11 failed assertions**. These are not mistakes in the tests. They are the API defects listed above (BUG_001 to BUG_003), which the tests are designed to catch. BUG_004 is a design issue, so its tests pass.

---

## 📝 Notes

- 🔑 Restful-Booker is a public practice API. The login `admin` / `password123` is published in its documentation.
- 🔄 The API resets its data periodically, so booking IDs in screenshots and reports will differ from a fresh run.

---

## 👨‍💻 About Me

I'm **Deepak Krishna R**, a fresher software tester based in Chennai.

- 🧰 Manual and automation testing: Selenium, Java, TestNG, Maven
- 📮 API testing with Postman
- 📋 Jira, Git and GitHub

**My other projects**

- 🛒 [Kartly](https://github.com/Deepak-Krishna-R-Official-2004/Automation-Testing-Project): Selenium + Java + TestNG framework with 125 automated test methods
- 🧪 [NexusOS](https://github.com/Deepak-Krishna-R-Official-2004/NexusOS-Manual-Testing-Project): manual testing project with 510 executed test cases and 51 logged defects
- 🔗 [LinkedIn](https://www.linkedin.com/in/deepak-krishna-r2004)

---

<div align="center">

⭐ If you found this project useful, consider giving it a star.

</div>
