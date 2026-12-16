# REST API Testing Using Postman

## Project Overview

This project demonstrates REST API testing using Postman and the JSONPlaceholder practice API.

The purpose of this project is to practice API testing techniques, validate HTTP responses, execute functional test scenarios, and automate API validation using JavaScript assertions in Postman.

## Objectives

- Understand REST APIs and HTTP methods.
- Perform API testing using Postman.
- Validate HTTP status codes and JSON responses.
- Perform positive and negative API testing.
- Write automated test scripts using JavaScript.
- Execute multiple API requests using Postman Collection Runner.
- Document test cases and execution results.

## Tools and Technologies

- Postman
- REST APIs
- JSON
- JavaScript
- GitHub
- Markdown

## API Under Test

JSONPlaceholder

Base URL: `https://jsonplaceholder.typicode.com`

JSONPlaceholder is a free fake online REST API used for testing and prototyping.

**Note:** POST, PUT, PATCH, and DELETE operations simulate successful responses. Changes are not permanently saved to the API database.

## Test Scenarios

| Test Case ID | Scenario | HTTP Method |
|---|---|---|
| TC-001 | Retrieve all posts | GET |
| TC-002 | Retrieve a specific post | GET |
| TC-003 | Create a new post | POST |
| TC-004 | Replace an existing post | PUT |
| TC-005 | Partially update an existing post | PATCH |
| TC-006 | Delete an existing post | DELETE |
| TC-007 | Request a non-existing post | GET |
| TC-008 | Request an invalid endpoint | GET |
| TC-009 | Test OPTIONS request | OPTIONS |

## Testing Activities

1. API Request Execution
2. HTTP Status Code Validation
3. JSON Response Validation
4. Response Time Validation
5. Positive API Testing
6. Negative API Testing
7. Functional Testing
8. Automated Test Execution
9. Test Case Documentation

## Automated Testing

Postman JavaScript assertions were used to validate:

- HTTP status codes
- Response headers
- JSON response structure
- Required response fields
- Expected response values
- Response time

The Postman Collection Runner was used to execute multiple API requests.

## Project Structure

```text
REST-API-Testing-Postman/
│
├── Postman/
├── Documentation/
├── Screenshots/
└── README.md
```

## How to Run the Project

1. Download or clone this repository.
2. Open Postman.
3. Import the Postman collection JSON file.
4. Import the Postman environment JSON file.
5. Select the JSONPlaceholder environment if your requests use its variables.
6. Open the imported collection.
7. Execute individual requests or use Collection Runner.
8. Review the test execution results.

## Skills Demonstrated

- Postman
- REST API Testing
- HTTP Methods
- JSON
- API Validation
- Functional Testing
- Negative Testing
- JavaScript Assertions
- Automated Test Execution
- Test Case Documentation

## Project Purpose

This project was developed as a practical learning exercise to strengthen my understanding of software testing and API testing fundamentals.
