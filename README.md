README – ProjectThree Android Application
Project Title:

ProjectThree – Inventory Management App

Developer:

Mubasil Choudhry
Southern New Hampshire University

Project Overview

ProjectThree is an Android application designed to help users manage and track items efficiently.
The app provides a login and registration system, CRUD (Create, Read, Update, Delete) functionality for managing inventory items, and optional SMS notifications for alerting users about inventory events.

This project demonstrates key competencies in Android development, including:

Designing a clean, intuitive user interface (UI)

Implementing SQLite database integration for data persistence

Managing runtime permissions for SMS functionality

Following best coding practices (naming conventions, in-line comments, modularization)

Key Features

User Authentication

Users can register for a new account or log in with existing credentials.

Login details are stored securely in a local SQLite database.

Persistent Local Database

Uses SQLite to store user information and inventory items.

Data persists even when the app is closed and reopened.

CRUD Operations

Create: Add new inventory items.

Read: Display all items in a grid using a RecyclerView.

Update: Tap an item to edit details.

Delete: Long-press an item to remove it.

SMS Notification Feature

Sends SMS alerts for critical updates (e.g., low stock).

Permission-based — app continues functioning if the user denies SMS access.

Responsive Interface

Grid layout with clear typography and padding for readability.

Uses Android’s modern layout design principles.

Technical Specifications

Programming Language: Java

IDE: Android Studio

Database: SQLite

Minimum SDK Version: Android 7.0 (API 24)

Target SDK Version: Android 14 (API 34)

Permissions:

android.permission.SEND_SMS (optional, for notifications)

Installation and Running Instructions

Import the Project:

Open Android Studio.

Click File > Open, then select the extracted ProjectThree folder.

Build the Project:

Allow Gradle to sync automatically.

Click Build > Make Project or press Ctrl + F9.

Run the Application:

Click the Run ▶️ button or select Run > Run ‘app’.

Choose an Android Emulator or a physical device connected via USB.

Test Functionality:

Login/Register: Create a new account and log in.

Add Item: Tap Add Item and enter details.

Edit/Delete: Tap or long-press items for update or removal.

SMS Alert: Tap Send SMS Alerts to test SMS permission handling.

Generate APK (optional for submission):

Click Build > Build Bundle(s)/APK(s) > Build APK(s).

APK file will be located in:
app/build/outputs/apk/debug/app-debug.apk.

Known Limitations / Future Improvements

Passwords are stored in plain text (for demo purposes only).
Future updates will use encrypted or hashed storage for security.

The SMS alert system currently sends a static message; later versions could automate alerts based on thresholds.

Potential enhancements include:

Cloud backup support

CSV export/import

Dark mode

Push notifications

Credits

Developed by Mubasil Choudhry
for CS 360: Mobile Architect & Programming
Southern New Hampshire University

All components were implemented following Android development best practices and SNHU’s project rubric guidelines.
