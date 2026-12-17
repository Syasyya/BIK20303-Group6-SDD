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

### 5.5 NotificationService (Upgrade 2)

```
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

## 6. Design Review
