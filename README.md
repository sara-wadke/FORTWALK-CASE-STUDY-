# Case Study No. 5 – FORTWALK
## Single-Page Guide for a Hill-Fort Heritage Walk

**Student:** Sara Wadke  
**Roll No.:** 41  
**Subject:** Full Stack Development – I  
**Technology:** HTML5 only

## Project overview
FORTWALK is a single-page HTML5 guide for a hill-fort heritage walk. It provides information about the fort, a six-stop route, three example gates, items to carry and contact details. The page uses semantic HTML, accessible image alternative text, ordered and unordered lists, and in-page navigation.

> **Content note:** The assignment does not identify a specific fort. Therefore, this project uses general, illustrative heritage-walk content. Replace the sample gate descriptions, route details and placeholder contact details with verified information for the actual fort before public use.

## Folder structure
```text
FORTWALK_Case_Study_5_Sara_Wadke/
├── index.html
├── README.md
├── REPORT_Sara_Wadke.pdf
├── SUBMISSION_CHECKLIST.md
└── images/
    ├── hill-fort.svg
    ├── fort-route.svg
    └── fort-gateway.svg
```

## How to run
1. Download and extract the project ZIP.
2. Open the extracted folder in VS Code.
3. Open `index.html`.
4. Open it in a browser (or use the VS Code Live Server extension if available).
5. Check each Table of Contents link and each **Back to top** link.
6. Keep the `images` folder beside `index.html`; do not move or rename it unless you also update the image paths.

## HTML features used
- `<!DOCTYPE html>` and `<html lang="en">`
- UTF-8 character encoding and responsive viewport metadata
- Exactly one `<h1>`; section headings use `<h2>` and subheadings use `<h3>`
- Semantic elements: `header`, `nav`, `main`, `section`, `figure`, `figcaption`, `address`, `footer`
- Ordered list for the six route stops; unordered list for carry items
- Relative image paths such as `images/hill-fort.svg`
- Meaningful `alt` text for all three images
- Fragment links such as `href="#route"` and matching `id` attributes

## W3C HTML validation
1. Open the official Nu HTML Checker: https://validator.w3.org/nu/
2. Choose **File Upload** and upload `index.html`, or use **Text Input** and paste its contents.
3. Run the checker and review any messages.
4. If there are errors, correct them and validate again.
5. Save a genuine screenshot of the validator result showing **0 errors** as `validation-zero-errors.png` in this project folder.

The validator screenshot is a required submission item, but it is intentionally not fabricated or pre-filled in this package. It must be captured after you run the validator.

## Required browser screenshot
Open the finished page at desktop width, make sure the page is displayed clearly, and capture a browser screenshot. Save it as `fortwalk-desktop-screenshot.png` in the project folder.

## GitHub submission
1. Create a **public** GitHub repository, for example `fortwalk-case-study-5`.
2. Upload `index.html`, `images/`, `README.md`, `REPORT_Sara_Wadke.pdf`, and `SUBMISSION_CHECKLIST.md`.
3. Add the two genuine screenshots described above.
4. Copy the public repository URL and submit it in LISA against Case Study No. 5.
5. Do not submit the sample email/phone as real contact information.

## Personalisation before submission
Confirm the student name and roll number on the report. Replace the sample contact details and, if your faculty expects a named real fort, update the route and gate descriptions using verified information.
