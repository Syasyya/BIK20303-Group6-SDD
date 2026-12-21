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

   
### 5.9 SettingsController
```text
PROCEDURE getSettings()
    settings ← ClinicSettings.getSettings()
    display settings
    RETURN settings
END PROCEDURE


PROCEDURE updateSettings(data)
    IF data.clinicName is empty
       OR data.officialEmail is empty
       OR data.contactNumber is empty THEN
        RETURN "Required clinic information is missing"
    END IF

    IF data.officialEmail is not in a valid email format THEN
        RETURN "Invalid email format"
    END IF

    ClinicSettings.updateSettings(data)
    RETURN "Clinic settings updated successfully"
END PROCEDURE
```
END PROCEDURE
```

## 6. Design Review

