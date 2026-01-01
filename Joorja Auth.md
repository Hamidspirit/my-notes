
# Authentication API Documentation

## General API prefix

```
joorja.com/api/v1/
```

## Authentication route

```
joorja.com/api/v1/auth/
```

This route lists all available authentication-related endpoints.

---

## Common Response Structure

All authentication endpoints return a unified response format:

```json
{
  "status": "success" | "error",
  "code": 200 | 201 | 400 | 404 | 429 | 500,
  "message": "Human-readable message",
  "data": { ... },
  "errors": [ ... ]
}
```

---

## Endpoints Overview

- Check User
    
- Send OTP
    
- Verify OTP
    
- Register
    
- Login (Password-based)
    

---

## 1. Check User

Determines whether a user exists by phone number and guides the frontend to login or registration.

### Method

```
POST
```

### Endpoint

```
/api/v1/auth/check_user/
```

### Input

```json
{
  "phone_number": "0910xxxxxx"
}
```

### Response

#### If user exists

```json
{
  "status": "success",
  "code": 200,
  "message": "User exists. Proceed to login.",
  "data": {
    "exists": true,
    "next": "login"
  }
}
```

#### If user does not exist

```json
{
  "status": "success",
  "code": 200,
  "message": "User does not exist. Proceed to registration.",
  "data": {
    "exists": false,
    "next": "register",
    "otp_sent": true
  }
}
```

#### Validation error

```json
{
  "status": "error",
  "code": 400,
  "message": "Invalid input.",
  "errors": [
    {
      "field": "phone_number",
      "message": "Phone number is required and must be valid."
    }
  ]
}
```

---

## 2. Send OTP

Sends an OTP to a phone number for a specific purpose.

### Supported purposes

- `register`
    
- `login`
    
- `reset`
    

### Method

```
POST
```

### Endpoint

```
/api/v1/auth/send_otp/
```

### Input

```json
{
  "phone_number": "0910xxxxxx",
  "purpose": "register"
}
```

### Response

#### OTP sent successfully

```json
{
  "status": "success",
  "code": 200,
  "message": "OTP sent successfully.",
  "data": {
    "phone_number": "0910xxxxxx",
    "purpose": "register",
    "otp_sent": true
  }
}
```

#### User already exists (register)

```json
{
  "status": "error",
  "code": 400,
  "message": "Phone number is already registered.",
  "errors": [
    {
      "code": "user_already_exists",
      "field": "phone_number"
    }
  ]
}
```

#### User not found (login / reset)

```json
{
  "status": "error",
  "code": 404,
  "message": "User not found. Please register first.",
  "errors": [
    {
      "code": "user_not_found",
      "field": "phone_number"
    }
  ]
}
```

#### OTP rate limited

```json
{
  "status": "error",
  "code": 429,
  "message": "Too many OTP requests.",
  "errors": [
    {
      "code": "otp_rate_limited"
    }
  ]
}
```

---

## 3. Verify OTP

Verifies the OTP sent to the user and determines the next step.

### Method

```
POST
```

### Endpoint

```
/api/v1/auth/verify_otp/
```

### Input

```json
{
  "phone_number": "0910xxxxxx",
  "otp": "123456",
  "purpose": "register"
}
```

### Response

#### OTP verified for registration

```json
{
  "status": "success",
  "code": 200,
  "message": "OTP verified successfully. Proceed to registration.",
  "data": {
    "next": "register",
    "phone_number": "0910xxxxxx",
    "verified": true
  }
}
```

#### OTP verified for login or reset

```json
{
  "status": "success",
  "code": 200,
  "message": "OTP verified successfully.",
  "data": {
    "next": "authenticated",
    "access": "<jwt-access-token>",
    "refresh": "<jwt-refresh-token>"
  }
}
```

#### Invalid OTP

```json
{
  "status": "error",
  "code": 400,
  "message": "Invalid OTP.",
  "errors": [
    {
      "code": "otp_invalid",
      "field": "otp"
    }
  ]
}
```

#### OTP expired

```json
{
  "status": "error",
  "code": 400,
  "message": "OTP has expired.",
  "errors": [
    {
      "code": "otp_expired"
    }
  ]
}
```

---

## 4. Register

Completes user registration after OTP verification.

### Required fields

Only the following fields are required for registration:

- `phone_number`
    
- `first_name`
    
- `last_name`
    
- `password`
    

Other user fields are optional and can be completed later.

### Method

```
POST
```

### Endpoint

```
/api/v1/auth/register/
```

### Input

```json
{
  "phone_number": "0910xxxxxx",
  "first_name": "Ali",
  "last_name": "Ahmadi",
  "password": "StrongPassword123"
}
```

### Response

```json
{
  "status": "success",
  "code": 201,
  "message": "Registration successful.",
  "data": {
    "next": "authenticated",
    "access": "<jwt-access-token>",
    "refresh": "<jwt-refresh-token>",
    "user": {
      "id": 1,
      "phone_number": "0910xxxxxx",
      "first_name": "Ali",
      "last_name": "Ahmadi",
      "role": "guest"
    }
  }
}
```

---

## 5. Login (Password-based)

Authenticates an existing user using phone number and password.

### Method

```
POST
```

### Endpoint

```
/api/v1/auth/login/
```

### Input

```json
{
  "phone_number": "0910xxxxxx",
  "password": "StrongPassword123"
}
```

### Response

```json
{
  "status": "success",
  "code": 200,
  "message": "Login successful.",
  "data": {
    "next": "authenticated",
    "access": "<jwt-access-token>",
    "refresh": "<jwt-refresh-token>",
    "user": {
      "id": 1,
      "phone_number": "0910xxxxxx",
      "first_name": "Ali",
      "last_name": "Ahmadi",
      "role": "guest"
    }
  }
}
```

---

## Authentication Flow Summary

### Registration Flow

1. **Check user**
    
    - `/auth/check_user/`
        
    - If user does not exist → OTP sent
        
2. **Verify OTP**
    
    - `/auth/verify_otp/`
        
    - If successful → `next = register`
        
3. **Register**
    
    - `/auth/register/`
        
    - User is created and authenticated
        

---

### Login Flow (Password)

1. **Check user**
    
    - `/auth/check_user/`
        
    - If user exists → `next = login`
        
2. **Login**
    
    - `/auth/login/`
        
    - Tokens returned
        


### Login Flow (OTP)

1. **Send OTP**
    
    - `/auth/send_otp/` with purpose `login`
        
2. **Verify OTP**
    
    - `/auth/verify_otp/`
        
    - Tokens returned immediately


## 6. Reset Password

Allows a user to reset their password using OTP verification.

This flow is OTP-based and does **not** require the old password.

---

### Reset Password Flow Overview

1. User requests OTP for password reset
    
2. User verifies OTP
    
3. User submits new password
    
4. Password is updated successfully
    

---

## 6.1 Send OTP for Password Reset

### Method

```
POST
```

### Endpoint

```
/api/v1/auth/send_otp/
```

### Input

```json
{
  "phone_number": "0910xxxxxx",
  "purpose": "reset"
}
```

### Response

```json
{
  "status": "success",
  "code": 200,
  "message": "OTP sent successfully.",
  "data": {
    "phone_number": "0910xxxxxx",
    "purpose": "reset",
    "otp_sent": true
  }
}
```

If the phone number does not exist:

```json
{
  "status": "error",
  "code": 404,
  "message": "User not found. Please register first.",
  "errors": [
    {
      "code": "user_not_found",
      "field": "phone_number"
    }
  ]
}
```

---

## 6.2 Verify OTP (Reset Password)

This step verifies the OTP and authorizes the password reset.

### Method

```
POST
```

### Endpoint

```
/api/v1/auth/verify_otp/
```

### Input

```json
{
  "phone_number": "0910xxxxxx",
  "otp": "123456",
  "purpose": "reset"
}
```

### Response

```json
{
  "status": "success",
  "code": 200,
  "message": "OTP verified successfully.",
  "data": {
    "next": "authenticated",
    "access": "<jwt-access-token>",
    "refresh": "<jwt-refresh-token>"
  }
}
```

> Note:  
> After successful OTP verification for reset, the user is authenticated and allowed to reset their password.

---

## 6.3 Reset Password

Updates the user’s password after successful OTP verification.

### Method

```
POST
```

### Endpoint

```
/api/v1/auth/reset_password/
```

### Authentication

🔐 **Requires authentication**  
(access token obtained from OTP verification)

### Input

```json
{
  "new_password": "NewStrongPassword123"
}
```

### Response

```json
{
  "status": "success",
  "code": 200,
  "message": "Password reset successfully.",
  "data": {
    "next": "authenticated"
  }
}
```

---

### Validation Errors

Weak or invalid password:

```json
{
  "status": "error",
  "code": 400,
  "message": "Invalid password.",
  "errors": [
    {
      "field": "new_password",
      "message": "Password must meet minimum security requirements."
    }
  ]
}
```

---

## Reset Password Flow Summary

1. **Request OTP**
    
    - `/auth/send_otp/` with purpose `reset`
        
2. **Verify OTP**
    
    - `/auth/verify_otp/`
        
    - Tokens returned
        
3. **Reset Password**
    
    - `/auth/reset_password/`
        
    - Password updated successfully
        
