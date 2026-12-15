# School Management System — Student Dashboard 🎓

A complete Arabic (RTL) program for managing a school's or institute's students: students, grades, attendance, and statistics — in a single `index.html` file that works on phone and desktop with no installation and no internet.

## Suggested selling price

**$120** — the complete package (the program + customization of the school name, classes, and subjects + a usage walkthrough).

### Paid add-ons (upsells)

| Add-on | Price |
|---|---|
| School logo and custom colors | +$15 |
| Extra classes and subjects (up to 12 classes / 10 subjects) | +$20 |
| Printing grade cards / PDF report sheets | +$30 |
| Multiple accounts (admin + teachers) with passwords | +$50 |
| Cloud database version with sync between devices | +$80 |

## Features

- **Dashboard**: total students, present today, overall average, top student in the school.
- **CSS charts**: student distribution by class, average distribution, average per subject, and an attendance-rate donut.
- **Student management (CRUD)**: add, edit, delete — with an automatic registration number, guardian, and guardian's phone.
- **Grades**: 5 subjects (mathematics, Arabic, French, science, English) out of 20, with automatic average and appreciation (excellent/good/needs support), ranking, and medals for the top students.
- **Daily attendance**: present / late / absent in one tap, mark all present, and instant counters.
- **Search, filtering, and sorting**: by name, number, or guardian; by class and level; sorted by average, name, or class.
- **Automatic saving** in `localStorage` — data remains after closing the browser.
- **CSV export** that opens directly in Excel with Arabic text intact (students + grades + average + attendance).
- **Responsive design** for phone, tablet, and desktop, with no libraries or external links.

## How to run

Open `index.html` in any modern browser (Chrome / Edge / Firefox). The demo starts with 16 fictional students; the **↺ Demo data** button restores them, and they can be deleted to enter real students.

## Customizing for the client

1. **School name**: change the demo school name in the sidebar and page title.
2. **Classes**: edit the `CLASSES` list at the top of the script and the class list in the add form.
3. **Subjects**: edit `SUBJECTS` and the grade fields in the form (same keys).
4. **Colors**: the `:root` variables at the top of `<style>` (`--brand`, `--accent`, etc.).
5. **Initial data**: replace the `seed()` function with the client's students or leave it empty.

## Honest technical notes

- Data is local to one device (localStorage); syncing multiple devices requires the cloud version (paid add-on).
- Attendance is recorded for the current day only; an attendance archive across days is a possible add-on on request.
- There are no passwords in the base version; anyone who opens the file on the device can see the data.

## Ready-to-use sales listing

**Title:** I will build an Arabic school management system for you: students, grades, attendance, and statistics

**Description:** An easy Arabic program to manage your school or institute from phone or desktop: a student list with search and filtering, grades, averages, and top-student ranking, daily attendance recording in one tap, instant charts, and Excel export. I customize the school name, classes, subjects, and colors to your request, with a full usage walkthrough. Try the demo before ordering.

**Delivery:** 2 days — **Price:** $120
