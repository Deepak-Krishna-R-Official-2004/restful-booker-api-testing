Restful-Booker API Testing

API testing project on the Restful-Booker practice API. It includes a Postman collection with automated tests, 30 documented test cases, a bug report with evidence, and an HTML report generated with Newman.

Result: 30 test cases designed, 22 passed and 8 failed. The failures are 4 real defects found in the API.

What this project covers
All five HTTP methods: GET, POST, PUT, PATCH, DELETE
Authentication: token generation and token-protected requests
Positive and negative testing: valid data, invalid data, missing data, wrong tokens, non-existent IDs
Automated assertions: status codes, response body, data types, response time
Bug reporting: severity and priority, steps to reproduce, expected vs actual result, screenshot evidence
Tools used
Tool	Purpose
Postman	Building requests and writing automated tests (JavaScript)
Newman + htmlextra	Running the collection from the command line and generating the HTML report
Excel	Test cases and bug reports
Git and GitHub	Version control and portfolio
Project structure
restful-booker-api-testing/
├── postman/
│   ├── Restful-Booker-API-Tests.postman_collection.json
│   └── Restful-Booker.postman_environment.json
├── test-cases/
│   └── Restful-Booker-Test-Cases.xlsx
├── reports/
│   └── newman-report.html
├── screenshots/        (bug evidence)
└── README.md
Test case summary
Method	Test cases
GET	7
POST	12
PUT	4
DELETE	4
PATCH	3
Total	30

The full list, with preconditions, steps, test data, expected and actual results, is in test-cases/Restful-Booker-Test-Cases.xlsx. The workbook has four sheets: Test Cases, Bug Reports, Summary and How To Use.

Bugs found
Bug ID	Title	Severity	Priority
BUG_001	Server returns 500 Internal Server Error when a required field is missing or the request body is empty	Medium	P2
BUG_002	API accepts invalid booking data: checkout before check-in, wrong date format (stored as corrupted dates), negative price	High	P1
BUG_003	PUT, PATCH and DELETE on a non-existent booking ID return 405 Method Not Allowed instead of 404 Not Found	Low	P3
BUG_004	Failed login returns 200 OK with {"reason":"Bad credentials"} instead of an error status such as 401	Low	P4

Full details for each bug, including steps to reproduce, request body, expected and actual result, and impact, are in the Bug Reports sheet of the Excel file. Evidence screenshots are in the screenshots folder.

Example of BUG_001, a missing lastname returning 500:

BUG_001 missing lastname returns 500

Other API behaviours noted
GET /ping returns 201 Created rather than 200.
A successful DELETE returns 201 Created.
POST /booking wraps the result in a booking object, while PUT and PATCH return the booking fields directly.
How to run the tests

Prerequisites: Node.js installed.

Clone the repository:
git clone https://github.com/Deepak-Krishna-R-Official-2004/restful-booker-api-testing.git
cd restful-booker-api-testing
Install Newman and the HTML reporter:
npm install -g newman newman-reporter-htmlextra
Run the collection:
newman run postman/Restful-Booker-API-Tests.postman_collection.json -e postman/Restful-Booker.postman_environment.json -r cli,htmlextra --reporter-htmlextra-export reports/newman-report.html --reporter-htmlextra-title "Restful-Booker API Test Report"
Open reports/newman-report.html in your browser.

Run in Postman instead: import both files from the postman folder, select the Restful-Booker Environment, and run the collection.

Expected result: the run shows 11 failed assertions. These are not mistakes in the tests. They are the API defects listed above (BUG_001 to BUG_003), which the tests are designed to catch. BUG_004 is a design issue, so its tests pass.

Notes
Restful-Booker is a public practice API. The login admin / password123 is published in its documentation.
The API resets its data periodically, so booking IDs in screenshots and reports will differ from a fresh run.
About me


