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

### 5.2 AppointmentController: Book Appointment

**Module Name:** AppointmentController

**Function:** getAvailableSlots(doctorID, date)

**Description:**
Displays the available time slots for a selected doctor
on a specific date.

#### PDL Pseudocode: Get Available Slots

PROCEDURE getAvailableSlots(doctorID, date)

    // Patient selects a doctor and date

    schedule = DoctorSchedule.getSchedule(doctorID, date)

    IF schedule does not exist THEN
        displayAvailableSlots(empty list)
        RETURN
    END IF

    slots = split schedule from startTime to endTime
            by slotMinutes

    FOR each slot IN slots

        IF an appointment with status not "Cancelled"
           exists at the slot THEN

            remove slot from slots

        END IF

    END FOR

    displayAvailableSlots(slots)

END PROCEDURE


#### PDL Pseudocode: Submit Booking

**Function:** submitBooking(doctorID, date, time, patientID)

**Description:**
Creates a new appointment with Pending status
and sends a notification to the patient.

PROCEDURE submitBooking(doctorID, date, time, patientID)

    // Patient selects a time slot and submits booking

    processBooking(bookingDetails)

    validateBookingInformation()

    slotFree = DoctorSchedule.checkSlotOccupancy(
        doctorID, date, time
    )

    IF input is invalid OR slotFree = FALSE THEN

        slotOccupied()
        bookingFailure(message)
        displayErrorMessage(message)

        // Patient chooses another available slot

    ELSE

        slotAvailable()

        appointmentID = Appointment.createAppointment(
            details, status = "Pending"
        )

        // Set the active slot key
        activeSlotKey = doctorID + date + time

        NotificationService.createNotification(
            patientID, appointmentID, "Pending"
        )

        bookingSuccess(appointmentDetails)

        // Display confirmation within 5 seconds
        displayBookingConfirmation()

    END IF

END PROCEDURE

## 6. Design Review
