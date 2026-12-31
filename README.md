# User Management API Testing – Postman

## Project Overview
This project focuses on testing RESTful APIs using Postman. It covers user management operations and validates API responses through automated test scripts.

## Tools and Technologies
- Postman
- JavaScript (Postman test scripts)
- JSON
- REST API
- JSONPlaceholder (Practice API)
- GitHub

## API Endpoints Tested

| HTTP Method | Request | Description |
|---|---|---|
| GET | `/users` | Retrieve all users |
| GET | `/users/1` | Retrieve a single user |
| POST | `/users` | Create a new user |
| PUT | `/users/1` | Update an existing user |
| PATCH | `/users/1` | Partially update a user |
| DELETE | `/users/1` | Delete a user |
| GET | `/users/999` | Test a non-existing user |

## Testing Coverage
- HTTP status code validation
- Response body and JSON structure validation
- Response field validation
- Response time validation
- Positive and negative test scenarios
- Automated test scripts using JavaScript
- Collection execution using Postman Collection Runner

## Test Execution
The Postman collection contains automated test scripts for each API request. The collection can be imported into Postman and executed using the Collection Runner.

## Practice API
[JSONPlaceholder](https://jsonplaceholder.typicode.com/)

**Note:** JSONPlaceholder is a fake online REST API for testing and prototyping. Create, update and delete operations simulate responses and do not permanently modify stored data.

## Repository Contents
- `User_Management_API_Testing.postman_collection.json` – Exported Postman collection containing API requests and automated tests.

## Author
Nushrath Jameel

GitHub: [NushrathJameel](https://github.com/NushrathJameel)
