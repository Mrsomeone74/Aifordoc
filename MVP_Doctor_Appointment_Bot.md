# MVP — AI Doctor Appointment Chatbot

**Project Name:** ClinicBot  
**Version:** 1.0 MVP  
**Platform (Testing):** Telegram → WhatsApp (after testing)  
**Total Cost:** ₹0  

---

## Problem Statement

Doctors and small clinics lose time managing appointment bookings manually over WhatsApp. Patients message at odd hours, the doctor has to check their schedule, reply, confirm — all done by hand. There is no system, no structure, and no automation.

---

## What This Bot Does

An AI-powered chatbot that sits on the clinic's messaging number and handles appointment booking conversations automatically, 24/7, without the doctor needing to do anything.

---

## Core Features (MVP)

### 1. Intelligent Message Understanding
The bot reads every incoming message and decides what the patient wants. It does not blindly reply to everything. It classifies the message into one of these intents:

- **BOOK_APPOINTMENT** — Patient wants to schedule a visit
- **CANCEL_APPOINTMENT** — Patient wants to cancel an existing booking
- **CHECK_APPOINTMENT** — Patient wants to know their booking details
- **GENERAL_QUERY** — General question about clinic (timing, location, fees)
- **OTHER** — Anything outside scope (medical advice, etc.) → politely redirected

### 2. Appointment Booking Flow
When a patient wants to book:
1. Bot checks the Google Sheet for available slots
2. Shows available dates and times to the patient
3. Patient picks a slot
4. Bot confirms the booking and saves it to the sheet
5. Bot sends a confirmation message to the patient
6. Bot notifies the doctor that a new appointment was booked

### 3. Doctor-Controlled Schedule (Google Sheets)
The doctor manages their availability through a simple Google Sheet:

| Date | Time | Patient Name | Phone Number | Status |
|------|------|-------------|--------------|--------|
| 16 Apr | 10:00 AM | — | — | Available |
| 16 Apr | 11:00 AM | Ravi Mehta | 9876543210 | Booked |
| 16 Apr | 12:00 PM | — | — | Available |
| 17 Apr | 9:00 AM | — | — | Available |

- Doctor adds new rows to open new slots
- Doctor deletes rows or marks them Unavailable to block time
- Works from phone or computer — no app needed
- Bot reads and writes to this sheet in real time

### 4. Cancellation
- Patient sends "CANCEL" or asks to cancel
- Bot finds their booking in the sheet
- Marks the slot as Available again
- Sends confirmation to patient

### 5. Out-of-Scope Handling
If a patient asks for medical advice or anything the bot cannot handle, it replies:
> "For medical queries, please contact Dr. [Name] directly. I can only help with appointment bookings."

---

## Tech Stack (All Free)

| Component | Tool | Why |
|-----------|------|-----|
| Messaging (testing) | Telegram + BotFather | Free, instant setup, no SIM needed |
| Messaging (production) | WhatsApp Cloud API (Meta) | Official, free, no ban risk |
| AI Brain | Google Gemini Flash 1.5 | Free tier: 1500 requests/day |
| Schedule Storage | Google Sheets + Sheets API | Free, doctor edits like a normal spreadsheet |
| Backend Server | Python + Flask | Simple, beginner-friendly |
| Hosting | Render.com (free tier) | No credit card, cloud hosted |
| Uptime Pinger | UptimeRobot | Keeps Render from sleeping, free |

**Everything runs in the cloud. No GPU needed. Weak laptop is fine.**

---

## System Architecture

```
Patient sends message
        ↓
Telegram / WhatsApp
        ↓
Flask Server (Render.com)
        ↓
Gemini AI — understands intent
        ↓
        ├── BOOK → Read Google Sheet → Show slots → Confirm → Write booking
        ├── CANCEL → Find booking → Mark available → Confirm
        ├── CHECK → Find booking → Show details
        ├── GENERAL → Answer from preset FAQ
        └── OTHER → Redirect message
        ↓
Reply sent back to patient
        ↓
(If booked/cancelled) → Notify doctor's number
```

---

## What the Doctor Sees

The doctor does not need to install anything or learn any new tool.

- **Google Sheets** — already familiar, opens on phone
- **Telegram/WhatsApp notification** — whenever someone books, doctor gets a message on their own number: *"New booking: Ravi Mehta — April 16 at 10:00 AM"*
- **To add slots** — doctor adds a new row in the sheet
- **To block time** — doctor deletes the row or changes status to Unavailable

---

## What the Patient Sees

Patient messages the clinic number on Telegram/WhatsApp and gets a natural conversation:

```
Patient:  Hi, I want to book an appointment

Bot:      Hello! I'm the assistant for Dr. Sharma's clinic.
          Here are the available slots:

          1. April 16 — 10:00 AM
          2. April 17 — 9:00 AM
          3. April 17 — 11:30 AM

          Which slot works for you?

Patient:  Option 1 please

Bot:      Got it! Please share your name and phone number.

Patient:  Ravi Mehta, 9876543210

Bot:      ✅ Appointment confirmed!
          Dr. Sharma's Clinic
          Date: April 16
          Time: 10:00 AM
          Reply CANCEL anytime to cancel.
```

---

## Limitations in MVP

- No payment collection (future version)
- No reminder messages before appointment (future version)
- No multi-doctor support (single doctor only in MVP)
- Render free tier sleeps after inactivity — first message after sleep may take 20-30 seconds (fixed with UptimeRobot pinger)
- WhatsApp production version needs a dedicated SIM for the bot number

---

## Build Phases

### Phase 1 — Telegram MVP (Testing)
- Set up BotFather token
- Set up Google Sheet structure
- Build Flask server with Gemini integration
- Connect Google Sheets API
- Deploy to Render
- Test full booking flow

### Phase 2 — Polish & Stability
- Add cancellation flow
- Add doctor notification on booking
- Add UptimeRobot to prevent sleep
- Test edge cases (wrong inputs, full slots, etc.)

### Phase 3 — WhatsApp Migration
- Get Meta developer account
- Get dedicated SIM for clinic number
- Swap Telegram layer for WhatsApp Cloud API
- Everything else stays the same

---

## Future Features (Post-MVP)

- Appointment reminders (bot messages patient 1 hour before)
- Multi-language support (Hindi/Gujarati)
- PDF prescription upload
- Multiple doctors in one clinic
- Analytics dashboard (how many bookings per week, etc.)
- Patient history (returning patients skip the name/number step)

---

## Summary

| Item | Detail |
|------|--------|
| Total Cost | ₹0 |
| Hardware Needed | Any laptop with a browser |
| GPU Needed | No |
| Time to MVP | 1-2 weekends |
| Coding Language | Python |
| Skill Level Required | Beginner–Intermediate |
