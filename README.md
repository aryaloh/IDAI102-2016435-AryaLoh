# 💊 MedTimer – Your Daily Medicine Companion

## 1. Introduction

MedTimer is a simple and user-friendly medicine management application developed using Python and Streamlit. It is designed to help people organise their daily medication schedules, keep track of medicines they have taken, and monitor their daily progress.

The application focuses particularly on older adults, caregivers, and individuals who manage multiple medicines throughout the day.

MedTimer aims to make medicine tracking easier, more organised, and less stressful through a simple dashboard and easy-to-understand features.

## 2. Problem Statement

Many people struggle to remember their daily medicine schedules, especially when they need to take multiple medicines at different times.

Forgetting whether a medicine has already been taken can also create confusion. This can make daily medication management difficult for individuals and their caregivers.

MedTimer addresses this problem by providing a centralised platform where users can organise their medicine schedules and record their progress.

## 3. Project Objectives

The main objectives of MedTimer are:

- To simplify daily medicine management.
- To help users maintain an organised medication schedule.
- To reduce confusion about whether medicines have been taken.
- To provide a clear overview of daily medication progress.
- To encourage consistency through progress tracking and achievements.
- To create an accessible interface that is easy to navigate.

## 4. Target Audience

MedTimer is designed for:

- **Older Adults:** Individuals who need assistance organising their daily medicines.
- **Caregivers:** People who help family members manage their medication schedules.
- **Individuals with Busy Schedules:** People who want a convenient way to track their medicines.
- **People Managing Multiple Medicines:** Users who need a structured overview of different medicines and their schedules.

## 5. Key Features

### A. Medicine Management
- Add new medicines to the daily schedule.
- Enter medicine names and scheduled times.
- Edit existing medicine information.
- Delete medicines that are no longer required.

### B. Daily Medicine Tracking
- View scheduled medicines in one place.
- Mark medicines as taken.
- Check the status of scheduled medicines.
- Identify upcoming, due, and completed doses.

### C. Dashboard
- View an overview of daily medication activity.
- Track the number of medicines taken and pending.
- View daily progress through a visual dashboard.

### D. Achievements and Motivation
- Track progress through achievement features.
- Encourage users to maintain consistency.
- Make medication management more engaging.

### E. Activity History
- View recorded medication activities.
- Keep track of medicine-related actions within the application.

## 6. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Creating the interactive web application |
| Pandas | Organising and handling tabular data |
| Datetime | Managing dates and scheduled times |
| GitHub | Source code management |
| Streamlit Cloud | Application deployment |

## 7. How Does MedTimer Work?

MedTimer follows a simple process:

1. The user opens the application.
2. The user adds medicines with their names and scheduled times.
3. The medicines appear in the daily schedule.
4. The user checks the status of each medicine.
5. After taking a medicine, the user marks it as taken.
6. The dashboard updates to reflect the recorded activity.

This process provides a simple way to organise and monitor daily medication routines.

## 8. User Interface and Design

MedTimer uses a clean and minimal interface to make navigation easier.

The design focuses on:

- A soft sage-green and warm cream colour palette.
- Clear headings and readable text.
- Simple navigation.
- Organised information cards.
- Easy-to-understand medicine statuses.

The overall design aims to make the application approachable, especially for users who may not be comfortable with complicated technology.

## 9. Python Concepts Implemented

The project demonstrates the practical application of several Python programming concepts:

- **Variables:** Store medicine information and application data.
- **Lists:** Organise multiple medicine records.
- **Dictionaries:** Store individual medicine details.
- **Functions:** Separate different application operations into reusable blocks of code.
- **Conditional Statements:** Determine medicine statuses and handle user actions.
- **Loops:** Display multiple medicine records.
- **Datetime Module:** Work with dates and scheduled medication times.
- **Pandas:** Organise and display structured information.

These concepts help make the application organised, functional, and easier to maintain.

## 10. Installation and Setup

To run MedTimer locally:

**Step 1:** Clone the GitHub repository.

```bash
git clone https://github.com/aryaloh/MedTimer.git
```

**Step 2:** Open the project folder.

```bash
cd MedTimer
```

**Step 3:** Install the required dependencies.

```bash
pip install -r requirements.txt
```

**Step 4:** Run the Streamlit application.

```bash
streamlit run app.py
```

The application will open in your default web browser.

## 11. How to Use MedTimer

1. Open the MedTimer application.
2. Navigate to the medicine scheduling section.
3. Enter the name of the medicine.
4. Select its scheduled time.
5. Add the medicine to your schedule.
6. View your daily medicine list.
7. Mark medicines as taken when appropriate.
8. Check your dashboard and activity history to review your progress.

## 12. Limitations

Although MedTimer provides a convenient way to organise medication schedules, it has certain limitations:

- It is not a replacement for professional medical advice.
- Users must enter their medicine information correctly.
- The application does not independently verify whether a medicine has actually been taken.
- Automatic medical notifications are not currently part of the implemented functionality.
- Data persistence across sessions depends on the application's current storage implementation.

## 13. Future Improvements

Possible future developments include:

- Automatic medicine reminders and notifications.
- Persistent storage using a database.
- Weekly medication adherence reports.
- Downloadable progress reports.
- More detailed achievement and streak systems.
- A dedicated caregiver dashboard.
- Improved
