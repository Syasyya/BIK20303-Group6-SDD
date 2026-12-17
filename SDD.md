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
## 6. Design Review
