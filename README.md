LİBRARY DESK MANAGEMNT SYSTEM (Kiosk)

This project is a Library Desk Management System designed for libraries where users occupy desks through a kiosk system.
The system manages desk availability, records user sessions, and ensures that each desk can only be used for a limited time.

The project is implemented using Oracle SQL and PL/SQL and demonstrates database design, triggers, and stored procedures.

Project Purpose

Libraries often need a system to manage desk usage efficiently.
This project aims to:

Track which user is sitting at which desk

Limit desk usage to 90 minutes

Automatically update desk availability

Prevent a user from occupying more than one desk at the same time

Keep a record of all desk usage sessions

Database Structure

The system consists of the following main tables:

KULLANICI_TIPLERI
Stores different user types such as student, staff, and guest.

KULLANICILAR
Stores user information including ID, name, and user type.

KONUMLAR
Represents the locations of desks in the library (floors or sections).

MASALAR
Stores desk information and their current status (available or occupied).

FIS_KAYITLARI
Stores session records when a user occupies a desk.

System Logic
Desk Assignment

When a user sits at a desk:

A new session record is inserted into FIS_KAYITLARI

A trigger automatically updates the MASALAR table

The desk status becomes occupied

90 Minute Usage Rule

Each desk can be used for a maximum of 90 minutes.

When the time expires:

The desk becomes available again

The session record is marked as inactive

Stored Procedure

The system includes a stored procedure called OTURT_KULLANICI.

This procedure:

Checks if the user already has an active session

Prevents multiple desk usage by the same user

Creates a new session with a 90 minute duration

Example usage:

BEGIN
OTURT_KULLANICI('1011', 11);
END;
Technologies Used

Oracle SQL

PL/SQL

Database Triggers

Stored Procedures

