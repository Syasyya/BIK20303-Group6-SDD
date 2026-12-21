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

```text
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
```

#### PDL Pseudocode: Logout

**Function:** Logout()

**Description:**
Ends the current user's session and redirects
the user to the login page.

```text
PROCEDURE Logout()

    deleteSession()
    redirectToLoginPage()

END PROCEDURE
```

### 5.2 AppointmentController: Book Appointment

**Module Name:** AppointmentController

**Function:** getAvailableSlots(doctorID, date)

**Description:**
Displays the available time slots for a selected doctor
on a specific date.

#### PDL Pseudocode: Get Available Slots

```text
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
```

#### PDL Pseudocode: Submit Booking

**Function:** submitBooking(doctorID, date, time, patientID)

**Description:**
Creates a new appointment with Pending status
and sends a notification to the patient.

```text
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
```

### 5.3 AppointmentController: Manage Appointment

#### `getAppointmentList(userID, role)`

Gets the appointments for the Appointment page. Admin sees all, Doctor sees own, Patient sees own. (Figure 6)

```text
// User selects Manage Appointment
appointments = Appointment.getAppointments(userID, role)

IF appointments is empty THEN
  displayAppointmentList(empty list, "No appointments found.")
  RETURN
END IF

sendAppointmentRecords(appointments)
displayAppointmentList(appointments)
```

#### `updateAppointment(appointmentID, newStatus, newSlot, userID, role)`

Checks and applies a Confirm, Cancel or Reschedule action. When an appointment is Cancelled, `activeSlotKey` is set to `NULL`, so the time slot is free again. The patient sees the new status on the Notifications page and on My Appointments. (Figure 6)

```text
// User selects an appointment and submits an action
currentStatus = status of the appointment

result = Appointment.validateAndUpdate(
  appointmentID,
  role,
  currentStatus,
  newStatus,
  newSlot
)

IF result is INVALID THEN
  // Role not allowed, wrong status change, or slot not free
  errorResponse(result.errorMessage)
  displayFailureMessage(result.errorMessage)
ELSE
  updateSuccessDetails(result.updatedAppointment)
  sendSuccessDetails(result.updatedAppointment)
  displayUpdatedAppointmentDetails()
END IF
```

### 5.4 ChatbotController

#### `sendMessage(text)`

Finds the doctors and free time slots for the dental concern of the patient. (Figure 7)

```text
// Patient enters a dental concern in the chatbot
Chatbot.sendMessage(text)
AILanguageService.processMessage(text)
sanitizeText()

keywordStatus = checkKeywords()

IF keywordStatus is INVALID THEN
    errorDetectKeyword()
    sendErrorMessage("Cannot understand the concern. Please describe it again.")
    displayErrorMessage()
ELSE
    predictedKeywords()
    rankedDoctors = Chatbot.checkAvailableDoctor()

    IF rankedDoctors is empty THEN
        displayErrorMessage("No doctor is available for this concern.")
    ELSE
        availableSlots = Chatbot.checkAvailableSlots()
        sendRankedDoctorList(rankedDoctors)
        displayRankedDoctorList()
        sendAvailableSlots(availableSlots)
        displayAvailableSlots()
    END IF
END IF
```

#### `openBooking(doctor)`

Opens the booking page with the doctor and time slot that the patient selected. (Figure 7)

```text
// Patient selects a doctor and a time slot from the recommendation
formBookingPage = Chatbot.getFormBookingPage(doctor)
sendFormBookingPage(formBookingPage)
displayFormBookingPage()
```

### 5.5 NotificationService (Upgrade 2)

```text
PROCEDURE triggerReminderGenerator()   // every 15 minutes (Figure 8)
    list = Appointment.findDueAppointments()   // Pending/Confirmed, within 24 hours
    IF list is empty THEN
        RETURN
    END IF
    FOR EACH appointment IN list
        IF appointment time is within 2 hours THEN
            type = "Reminder2h"
        ELSE
            type = "Reminder24h"
        END IF
        IF no Notification of this type exists for the appointment THEN
            title = "Appointment Reminder"
            message = appointment details
            Notification.save(appointment.patientID, appointment.appointmentID,
                              title, message, type)   // isRead = FALSE
        END IF
    END FOR
END PROCEDURE

PROCEDURE createNotification(patientID, appointmentID, status)   // (Figure 5)
    IF patientID is empty OR appointmentID is empty THEN
        RETURN error "Missing patient or appointment"
    END IF
    title = "Appointment " + status
    message = appointment details + status
    Notification.save(patientID, appointmentID, title, message,
                      "StatusChange")   // isRead = FALSE
    RETURN success
END PROCEDURE

PROCEDURE getNotifications(patientID)   // patient clicks bell icon (Figure 8)
    list = Notification.findByPatient(patientID)   // newest first
    IF list is empty THEN
        RETURN empty list
    END IF
    FOR EACH notification IN list
        notification.appointmentStatus =
            Appointment.getStatus(notification.appointmentID)
    END FOR
    RETURN list   // Notifications page then displays it
END PROCEDURE

PROCEDURE markAsRead(patientID)   // (Figure 8)
    IF patientID is empty THEN
        RETURN error "Missing patient"
    END IF
    Notification.markAsRead(patientID)   // set isRead = TRUE for this patient's unread notifications
    RETURN success
END PROCEDURE
```

### 5.6 DoctorController

Used by the Admin on the Manage Doctor page.

```text
PROCEDURE addDoctor(data)
    IF name, email or password is empty OR email already exists THEN
        displayErrorMessage()
        RETURN
    END IF
    create User (role = Doctor) and Doctor record
    save doctor's specialties in DoctorSpecialty
    displaySuccessMessage()
END PROCEDURE

PROCEDURE updateDoctor(id, data)
    IF doctor with id does not exist OR data is invalid THEN
        displayErrorMessage()
        RETURN
    END IF
    update Doctor, User and DoctorSpecialty records
    displaySuccessMessage()
END PROCEDURE

PROCEDURE setSchedule(id, data)
    IF doctor with id does not exist OR startTime >= endTime THEN
        displayErrorMessage()
        RETURN
    END IF
    save dayOfWeek, startTime, endTime, slotMinutes in DoctorSchedule
    displaySuccessMessage()
END PROCEDURE

PROCEDURE deleteDoctor(id)
    IF doctor with id does not exist THEN
        displayErrorMessage()
        RETURN
    END IF
    set Doctor.isActive = FALSE   // soft delete, old appointments are kept
    displaySuccessMessage()
END PROCEDURE
```

### 5.7 SpecialtyController

```text
PROCEDURE addSpecialty(data)
    IF data.name is empty THEN
        RETURN "Specialty name is required"
    END IF

    IF a specialty with data.name already exists THEN
        RETURN "Specialty already exists"
    END IF

    save new MedicalSpecialty using data
    RETURN "Specialty added successfully"
END PROCEDURE


PROCEDURE updateSpecialty(id, data)
    specialty ← find MedicalSpecialty by id

    IF specialty does not exist THEN
        RETURN "Specialty not found"
    END IF

    IF data is invalid THEN
        RETURN "Invalid specialty information"
    END IF

    update specialty using data
    save specialty
    RETURN "Specialty updated successfully"
END PROCEDURE


PROCEDURE deleteSpecialty(id)
    specialty ← find MedicalSpecialty by id

    IF specialty does not exist THEN
        RETURN "Specialty not found"
    END IF

    IF a doctor still uses this specialty THEN
        RETURN "Specialty is in use"
    END IF

    delete specialty
    RETURN "Specialty deleted successfully"
END PROCEDURE
```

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

### 5.9 SettingController

**Module Name:** SettingController

**Description:**
Allows the Admin to view and update system settings.

#### PDL Pseudocode: Get Settings

PROCEDURE getSettings()

    settings = Setting.getSettings()

    IF settings does not exist THEN
        DISPLAY "Settings not found"
        RETURN failure
    END IF

    displaySettings(settings)

    RETURN success

END PROCEDURE


#### PDL Pseudocode: Update Settings

PROCEDURE updateSettings(data)

    IF data is invalid THEN
        DISPLAY "Invalid settings information"
        RETURN failure
    END IF

    Setting.updateSettings(data)

    DISPLAY "Settings updated successfully"

    RETURN success

END PROCEDURE

## 6. Design Review