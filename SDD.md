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

### 5.1 AuthController Module

**Module Name:** AuthController

**Function:** Login(username, password)

**Description:**
Checks the username and password and redirects
the user to the dashboard based on their role.

#### PDL Pseudocode: Login

PROCEDURE Login(username, password)

    submitCredentials(username, password)

    user = User.findByUsername(username)

    IF user is null THEN
        loginFailure("Invalid username or password")
        displayErrorMessage("Invalid username or password")
        RETURN
    END IF

    IF user.isLocked = TRUE THEN
        accountLocked()
        displayContactAdministratorMessage()

    ELSE IF validateCredentials(user, password) = TRUE THEN

        User.resetFailedAttempts()

        role = user.role
        session = createSession(user.userID, role)

        loginSuccess(session, role)
        redirectToDashboard(role)
        displayDashboard(role)

    ELSE

        failedAttempts = User.incrementFailedAttempts()

        checkFailedAttempts()

        IF failedAttempts >= 3 THEN
            User.lockAccount()
            accountLocked()
        END IF

        loginFailure(errorMessage)
        displayErrorMessage(errorMessage)

    END IF

END PROCEDURE


#### PDL Pseudocode: Logout

**Function:** Logout()

**Description:**
Ends the current user's session and redirects
the user to the login page.

PROCEDURE Logout()

    deleteSession()
    redirectToLoginPage()

END PROCEDURE

## 6. Design Review
