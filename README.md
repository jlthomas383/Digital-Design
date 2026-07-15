# RFID Age Verification System

This project is an RFID-based age verification sketch for a Raspberry Pi Pico using the Freenove RFID library.

## Overview

The sketch scans an RFID card, looks up the card UID in a small built-in user database, calculates the user's age from their date of birth, and then controls two LEDs:

- Green LED: access granted
- Red LED: access denied

## Features

- RFID card scanning
- Built-in user database
- Date of birth storage
- Automatic age calculation
- LED-based access status

## Files

- [rfid-scanner.ino](rfid-scanner.ino): main Arduino sketch

## Hardware

The sketch uses these pins:

- RFID SPI pins: `16` (RX), `17` (CS), `18` (SCK), `19` (TX)
- Green LED: `14`
- Red LED: `15`

## Required Libraries

- `SPI`
- `Freenove_RFID_Lib_for_Pico`

## How It Works

1. The RFID reader waits for a card.
2. When a card is detected, the UID is read and converted to a string.
3. The UID is matched against the user database.
4. If the user is found, the sketch calculates their age.
5. If the age is at least 18, access is granted and the green LED turns on.
6. If the user is underage or not registered, access is denied and the red LED turns on.

## User Database

The sketch currently includes two sample users:

- `C90F4F06`
- `257D0207`

You can add more users by editing the `users[]` array in the sketch.

## Notes

- The current date used for age calculation is hardcoded in the sketch.
- To make this system more dynamic, replace the fixed date values with a real-time clock or network time source.
