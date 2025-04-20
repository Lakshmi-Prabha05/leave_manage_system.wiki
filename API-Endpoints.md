# API Endpoints

## POST /login
Used to authenticate a user.
- **Request Body**:
  ```json
  { "username": "emp", "password": "1234" }

- **Response Body**:
    ```json
   { "role": "employee" }
## POST /apply-leave
Submits a new leave application.

- **Request Body**:
  json
  { "name": "John", "date": "2025-04-19", "reason": "Vacation" }

- **Response**:
  json
  { "message": "Leave submitted!" }

## GET /leaves
Returns the list of all leave applications.

## PUT /update-status/:id
Updates the leave status for the given ID.

- **Request Body**:
  json
  { "status": "Approved" }

- **Response**:
  json
 { "message": "Status updated!" }
