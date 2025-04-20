# API Endpoints

## POST /login
Used to authenticate a user.
- **Request Body**:
  ```json
  { "username": "emp", "password": "1234" }

- **Response Body**:
    ```json
   { "role": "employee" }
