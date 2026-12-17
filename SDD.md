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
## 5.3 AppointmentController: Manage Appointment

### `getAppointmentList(userID, role)`
Gets the appointments for the Appointment page. Admin sees all, Doctor sees own, Patient sees own. (Figure 6)

```text
// User selects Manage Appointment
appointments = Appointment.getAppointments(userID, role)
IF appointments is empty THEN
  displayAppointmentList(empty list, "No appointments found.")
  return
END IF
sendAppointmentRecords(appointments)
displayAppointmentList(appointments)


### `updateAppointment(appointmentID, newStatus, newSlot, userID, role)`
Checks and applies a Confirm, Cancel or Reschedule action. When an appointment is Cancelled, `activeSlotKey` is set to `NULL`, so the time slot is free again. The patient sees the new status on the Notifications page and on My Appointments. (Figure 6)

```text
// User selects an appointment and submits an action
currentStatus = status of the appointment
result = Appointment.validateAndUpdate(appointmentID, role,
                                      currentStatus, newStatus, newSlot)
IF result is INVALID THEN
  // role not allowed, wrong status change, or slot not free
  errorResponse(result.errorMessage)
  displayFailureMessage(result.errorMessage)
ELSE
  updateSuccessDetails(result.updatedAppointment)
  sendSuccessDetails(result.updatedAppointment)
  displayUpdatedAppointmentDetails()
END IF



## 6. Design Review
