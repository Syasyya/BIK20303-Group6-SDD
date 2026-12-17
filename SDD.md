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
### 5.1 Appointment Booking Module

```text
PROCEDURE BookAppointment(patientID, doctorID, requestedDateTime)

    IF patientID does not exist THEN
        RETURN "Patient account not found"
    END IF

    IF doctorID does not exist OR doctor is inactive THEN
        RETURN "Doctor is unavailable"
    END IF

    availableSlots ← GetAvailableSlots(doctorID, requestedDateTime.date)
    slotFound ← FALSE
    index ← 1

    WHILE index <= length(availableSlots) AND slotFound = FALSE
        IF availableSlots[index] = requestedDateTime.time THEN
            slotFound ← TRUE
        ELSE
            index ← index + 1
        END IF
    END WHILE

    IF slotFound = FALSE THEN
        RETURN "Selected appointment slot is unavailable"
    END IF

    IF an appointment already exists for doctorID and requestedDateTime THEN
        RETURN "Selected appointment slot has already been booked"
    END IF

    create appointment with patientID, doctorID, and requestedDateTime
    set appointment status to "Confirmed"
    save appointment
    create booking confirmation notification

    RETURN "Appointment booked successfully"

END PROCEDURE
```

## 6. Design Review
