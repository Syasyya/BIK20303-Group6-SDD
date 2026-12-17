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

### 5.6 DoctorController

Used by the Admin on the Manage Doctor page.

```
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

## 6. Design Review
