# Simple Book API Testing Project

## Project Overview

This project contains API test automation for the **Simple Book API** using Postman and Newman.

The main objective is to validate API endpoints, verify HTTP status codes, execute test assertions, and generate HTML execution reports.

## Tools & Technologies Used

- **Postman:** API testing and collection creation.
- **Newman:** Command-line execution of Postman collections.
- **Newman HTML Extra Reporter:** HTML test report generation.
- **Visual Studio Code:** Project development and management.
- **Git & GitHub:** Version control and project hosting.

## Project Structure

```text
Simple Book API testing/
│
├── postman/
│   ├── Simple Book API.postman_collection.json
│   └── Simple Book Env.postman_environment.json
│
├── reports/
│   └── API_Test_Report.html
│
├── README.md
├── .gitignore
```

## API Base URL

https://simple-books-api.glitch.me

## API Test Scenarios

The following API scenarios are covered in the Postman collection:

| Test Scenario                    | HTTP Method | Endpoint      |
| -------------------------------- | ----------- | ------------- |
| Check Status                     | GET         | /status       |
| Get Books                        | GET         | /books        |
| Single Book                      | GET         | /books/2      |
| Author / API Client Registration | POST        | /api-clients/ |
| Submit Order                     | POST        | /orders       |
| Get Orders                       | GET         | /orders       |
| Update Order                     | PATCH       | /orders/      |
| Get Updated Orders               | GET         | /orders/      |
| Delete Order                     | DELETE      | /orders/      |

## Prerequisites

Install the following before running the project:

1. Node.js and npm
2. Git
3. Visual Studio Code

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd "Simple Book API testing"
```

Install project dependencies:

```bash
npm install
```

## Running API Tests

Execute the Postman collection using Newman:

```bash
npx newman run "postman/Simple Book API.postman_collection.json" -e "postman/Simple Book Env.postman_environment.json" -r cli,htmlextra --reporter-htmlextra-export "reports/API_Test_Report.html"
```

## HTML Test Report

Newman HTML Extra Reporter generates a detailed HTML report containing:

- Total API requests executed
- Passed and failed test assertions
- Request and response details
- Response times
- Execution summary

### View HTML Report

Open the following file in your browser:

`reports/API_Test_Report.html`

## Test Execution Results

Test execution results are available in the generated HTML report.

The report is regenerated whenever the Newman collection is executed.

## Version Control

This project is maintained using Git and hosted on GitHub.

To push updates:

```bash
git add .
git commit -m "Updated API test collection and reports"
git push
```
