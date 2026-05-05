# Marvel Wiki Page PDF Downloader (UiPath)

## 📌 Overview

This project is an automation developed using UiPath to download PDF versions of Marvel Cinematic Universe (MCU) movie pages from Wikipedia.

The robot navigates to the MCU Wikipedia page, extracts movie links from the **Phase Four** section, and downloads each movie page as a PDF into a specified folder.

---

## 🎯 Objective

To automate the repetitive task of:

* Navigating multiple movie pages
* Downloading each page as PDF
* Organizing files into a structured folder

---

## ⚙️ Process Description

### Step 1: Open Website

* Navigate to MCU Wikipedia page
* URL: https://en.wikipedia.org/wiki/List_of_Marvel_Cinematic_Universe_films

### Step 2: Locate Phase Four Section

* Scroll and identify "Phase Four" table under "The Multiverse Saga"

### Step 3: Extract Movie Links

* Extract movie titles and URLs using **Extract Table Data**

### Step 4: Loop Through Movies

For each movie:

* Open movie page using URL
* Click **Tools**
* Click **Download as PDF**
* Click **Download**

### Step 5: Save Files

* Save PDFs into:

```
Desktop\Marvel Movies
```

### Step 6: Move Files

* Move downloaded files from Downloads folder to the destination folder

### Step 7: Repeat Until Complete

### Step 8: Close Browser

---

## 🧠 Key Features

* Dynamic data extraction from Wikipedia
* Loop automation for multiple items
* File handling (download + move)
* Error handling for missing elements
* File name sanitization (invalid characters removed)

---

## 🛠️ Technologies Used

* UiPath Studio (Modern Design)
* Web Automation
* Data Table Extraction
* File System Activities

---

## 📊 Process Flow Diagrams

### Basic Flow

(See `/Diagrams/ProcessFlow.png`)

### With UiPath Activities

(See `/Diagrams/ProcessFlow_With_UiPath_Notes.png`)

---

## 📁 Output

* PDF files for each Phase Four movie
* Stored in:

```
Desktop\Marvel Movies
```

---

## ⚠️ Challenges & Solutions

### Issue: Invalid File Names

Some movie titles contained invalid characters (e.g. `:`)

✔ Solution:

* Cleaned filenames using Regex before saving

---

### Issue: Dynamic Web Elements

Some UI elements were not consistent

✔ Solution:

* Used stable selectors and delays where necessary

---

## 🚀 How to Run

1. Open project in UiPath Studio
2. Ensure Chrome/Edge browser is installed
3. Run `Main.xaml`
4. Check output folder on Desktop

---

## 👨‍💻 Author

Intern Automation Project

---

## 💡 Notes

This project demonstrates real-world RPA practices including:

* Data extraction
* Automation loops
* File handling
* Error handling

---
