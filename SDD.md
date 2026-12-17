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

## 6. Design Review

## PDL: Appointment Booking Module

PROCEDURE BookAppointment(patientID, doctorID, date, time)

    IF patientID is empty THEN
        DISPLAY "Please select a patient"
        RETURN
    END IF

    IF doctorID is empty THEN
        DISPLAY "Please select a doctor"
        RETURN
    END IF

    IF date or time is empty THEN
        DISPLAY "Please select appointment date and time"
        RETURN
    END IF

    IF appointment slot is unavailable THEN
        DISPLAY "Appointment slot unavailable"
        RETURN
    ELSE
        SAVE appointment details
        DISPLAY "Appointment booked successfully"
    END IF

END PROCEDURE
