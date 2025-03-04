# Reminder App Wiki

Welcome to the Reminder App wiki! This documentation will help you understand how the application works, its features, and how to use them effectively.

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Technical Architecture](#technical-architecture)
- [User Guide](#user-guide)
- [API Documentation](#api-documentation)
- [Troubleshooting](#troubleshooting)

## Overview

The Reminder App is a web-based application that helps users manage their reminders and notifications. Built with Flask and modern web technologies, it provides an intuitive interface for creating, managing, and automating reminders.

## Features

### 1. Reminder Management
- **Add Reminders**: Create new reminders with date, description, and email
- **Edit Reminders**: Modify existing reminder details
- **Delete Reminders**: Remove unwanted reminders
- **Bulk Upload**: Import multiple reminders via CSV file

### 2. Notification System
- **Email Notifications**: Automated email reminders
- **Test Email Feature**: Verify email functionality
- **Frequency Options**: 
  - Once
  - Daily
  - Weekly
  - Monthly

### 3. Data Management
- **CSV Import/Export**: Bulk data handling
- **Database Reset**: Clear all reminders
- **Date Format Support**: Flexible date input formats

## Technical Architecture

### Backend (Flask)
```python
app/
├── app.py          # Main application file
├── models.py       # Database models
└── utils.py        # Utility functions
```

### Frontend
- **HTML5**: Modern semantic markup
- **CSS3**: Responsive design with custom properties
- **JavaScript**: Dynamic UI interactions
- **Font Awesome**: Icon system

### Database
- SQLite database
- Tables:
  ```sql
  CREATE TABLE reminders (
      id INTEGER PRIMARY KEY,
      date DATETIME,
      description TEXT,
      email TEXT,
      frequency TEXT,
      created_at DATETIME,
      last_sent DATETIME,
      end_date DATETIME
  );
  ```

## User Guide

### Adding a Reminder
1. Fill in the reminder form:
   - Date (DD-MM-YYYY)
   - Description
   - Email
   - Frequency
2. Click "Add Reminder"
3. Verify the reminder appears in the list

### CSV Upload
1. Download the sample CSV template
2. Fill in your reminders following the template format
3. Upload the completed CSV file
4. Verify all reminders are imported correctly

### Testing Email
1. Click "Test Email" button
2. Enter the target email address
3. Click "Send Test"
4. Check your inbox for the test email

### Editing Reminders
1. Find the reminder you want to edit
2. Click the "Edit" button
3. Modify the details in the modal
4. Click "Save Changes"

## API Documentation

### Endpoints

#### GET /get_reminders
Returns all reminders in JSON format.
```json
{
  "reminders": [
    {
      "id": 1,
      "date": "25-12-2024",
      "description": "Christmas Party",
      "email": "user@example.com",
      "frequency": "once"
    }
  ]
}
```

#### POST /add_reminder
Creates a new reminder.
```json
{
  "date": "25-12-2024",
  "description": "Christmas Party",
  "email": "user@example.com",
  "frequency": "once"
}
```

#### PUT /edit_reminder/<id>
Updates an existing reminder.
```json
{
  "date": "25-12-2024",
  "description": "Updated description",
  "email": "user@example.com",
  "frequency": "weekly"
}
```

#### DELETE /delete_reminder/<id>
Deletes a specific reminder.

#### POST /test_email
Sends a test email.
```json
{
  "email": "user@example.com"
}
```

## Troubleshooting

### Common Issues

#### Invalid Date Format
- Ensure dates are in DD-MM-YYYY format
- Check for proper date separators (-)
- Verify the date is valid

#### Email Not Received
1. Check spam folder
2. Verify email address is correct
3. Test with the "Test Email" feature
4. Check server logs for errors

#### CSV Upload Fails
1. Download the sample CSV template
2. Verify your CSV matches the template format
3. Check for special characters in descriptions
4. Ensure dates are in the correct format

### Error Messages

| Error | Solution |
|-------|----------|
| "Invalid date format" | Use DD-MM-YYYY format |
| "Email required" | Provide valid email address |
| "Database error" | Check server connection |
| "CSV format invalid" | Use sample template |

---

For additional support or feature requests, please [create an issue](https://github.com/yourusername/reminder-app/issues) on the GitHub repository.