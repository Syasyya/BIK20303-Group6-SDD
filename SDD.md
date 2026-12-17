# Software Design Document (SDD)

## Project Information

Project Title: PUTRA DENTAL APPOINTMENT MANAGEMENT SYSTEM 

Course: BIK20303 Software Design

Group: 6

## 1. Introduction

## 2. System Overview

## 3. System Architecture

## 4. System Modules

## 5. PDL Pseudocode

### 5.7 SpecialtyController

### 5.8 UserController

```text
PROCEDURE addUser(data)
    IF any required field is empty THEN
        RETURN "Required fields must be completed"
    END IF

    IF a user with data.username already exists THEN
        RETURN "Username already exists"
    END IF

    IF data.role is not "Admin" AND not "Doctor" AND not "Patient" THEN
        RETURN "Invalid user role"
    END IF

    hash data.password and store it as passwordHash
    save new User using data and passwordHash
    RETURN "User added successfully"
END PROCEDURE


PROCEDURE updateUser(id, data)
    user ← find User by id

    IF user does not exist THEN
        RETURN "User not found"
    END IF

    IF data is invalid THEN
        RETURN "Invalid user information"
    END IF

    update user using data
    save user
    RETURN "User updated successfully"
END PROCEDURE


PROCEDURE deleteUser(id)
    user ← find User by id

    IF user does not exist THEN
        RETURN "User not found"
    END IF

    IF user is the Admin currently logged in THEN
        RETURN "Cannot delete the logged-in Admin account"
    END IF

    delete user
    RETURN "User deleted successfully"
END PROCEDURE
```
## 6. Design Review
