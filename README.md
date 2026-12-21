# Diriyah School Trip Seat Booking

رحلة الدرعية: حجز مقاعد باص الرحلة المدرسية

[![Tests](https://github.com/TJFahad/rp05-final-school-trip/actions/workflows/tests.yml/badge.svg)](https://github.com/TJFahad/rp05-final-school-trip/actions/workflows/tests.yml)

## About

Diriyah School Trip Seat Booking lets students in Riyadh book one of the 45 seats on the school bus to At-Turaif in Diriyah, puts them on a waiting list when the bus is full, and holds each seat for 48 hours until a parent gives consent.

## How to use it

1. Open the trip page and type your name.

2. Press **Book a seat**. You get a seat, a place on the waiting list, or a message that booking is closed (it closes 3 days before the trip).

3. Ask your parent to give consent within 48 hours. Without consent the booking is cancelled and the seat goes to the next student on the waiting list.

Try it in your browser: **[live demo](https://TJFahad.github.io/rp05-final-school-trip/)**. The demo also shows the weather in Diriyah on the trip day, with a tip such as bringing a jacket for the 7:30 bus.

## The rules

| Rule | Value | In `rules.py` |
|---|---|---|
| Seats on the bus | 45 | `BUS_SEATS` |
| Booking closes | 3 days before the trip | `BOOKING_CLOSES_DAYS_BEFORE` |
| Bus is full | the student joins the waiting list | `can_book()` |
| Booking without parent consent | held for 48 hours, then cancelled | `CONSENT_HOLD_HOURS`, `booking_status()` |

## Run the tests

```bash
python -m pip install pytest
python -m pytest -v
```

| Case | Function call | Expected | What it checks |
|---|---|---|---|
| TC1 | `can_book(44, 10)` | `"booked"` | the last free seat (edge value) |
| TC2 | `can_book(45, 10)` | `"waiting_list"` | one past the edge: the bus is full |
| TC3 | `booking_status(False, 47)` | `"held"` | one hour before the 48-hour limit |
| TC4 | `booking_status(False, 48)` | `"cancelled"` | exactly at the 48-hour limit |
