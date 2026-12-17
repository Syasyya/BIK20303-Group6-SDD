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

## 5.4 ChatbotController

### `sendMessage(text)`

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

### `openBooking(doctor)`

Opens the booking page with the doctor and time slot that the patient selected. (Figure 7)

```text
// Patient selects a doctor and a time slot from the recommendation
formBookingPage = Chatbot.getFormBookingPage(doctor)
sendFormBookingPage(formBookingPage)
displayFormBookingPage()
```


## 6. Design Review

