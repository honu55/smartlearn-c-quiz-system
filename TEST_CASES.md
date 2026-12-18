# SmartLearn C Quiz System – Test Cases

This document outlines **12 test cases** used to verify the core features, input validation, edge cases, and persistent file storage (`questions.txt`, `students.txt`, `results.txt`, `topicstats.txt`) of the **SmartLearn Quiz and Practice System**.

---

## Quick Overview

| ID | Feature Tested | Category | Menu Option |
| :--- | :--- | :--- | :---: |
| **TC-01** | First-Time Setup & New Student Registration | Initialization & File I/O | Startup |
| **TC-02** | Returning Student Login | Authentication & File I/O | Startup / `6` |
| **TC-03** | Empty Student ID & Invalid Menu Input | Input Validation | Startup / Main Menu |
| **TC-04** | Adding a Valid Custom Question | Question Bank | `5` |
| **TC-05** | Rejecting an Incomplete Question | Input Validation | `5` |
| **TC-06** | No Matching Questions Filter | Edge Case | `1` / `2` |
| **TC-07** | Practice Mode: Invalid Input, Lowercase & Quit | Practice Mode | `1` |
| **TC-08** | Quiz Mode: Quit Blocked & Perfect Score (100%) | Quiz Mode & File I/O | `2` |
| **TC-09** | Quiz Mode: Skip (`S`) & Low Score (0%) | Quiz Mode & Boundaries | `2` |
| **TC-10** | Performance Analysis (`STRONG`, `WEAK`, Summary) | Analytics | `3` |
| **TC-11** | View Past Results | History & File I/O | `4` |
| **TC-12** | Switch Student & Data Isolation | Privacy / Multi-User | `6` → `3`, `4` |

---

## Detailed Test Cases

### 1. Setup, Login & Input Validation

#### TC-01: First-Time Setup & New Student Registration
* **Objective:** Verify default question bank creation, space trimming, and new student registration.
* **Pre-condition:** Delete any existing `.txt` files (`questions.txt`, `students.txt`, `results.txt`, `topicstats.txt`).
* **Steps:**
  1. Run the program (`./smartlearn`).
  2. Enter Student ID: ` STU001 ` *(with leading and trailing spaces)*.
  3. Enter Student Name: `Ragib Sindid Priam`.
* **Expected Result:**
  * Displays: `Question bank created with 24 sample questions.` and creates `questions.txt`.
  * Trims spaces and saves `STU001` cleanly in `students.txt`.
  * Displays: `Profile created. Welcome, Ragib Sindid Priam!`.

#### TC-02: Returning Student Login
* **Objective:** Confirm existing student profiles are read properly from `students.txt`.
* **Pre-condition:** `STU001` is already registered (from TC-01).
* **Steps:**
  1. Restart the program (or select Menu **`6. Switch Student`**).
  2. Enter Student ID: `STU001`.
* **Expected Result:**
  * Immediately displays: `Welcome back, Ragib Sindid Priam!` without asking for the name again.

#### TC-03: Empty Student ID & Invalid Menu Input
* **Objective:** Verify the program safely rejects empty strings, letters, and out-of-range numbers.
* **Pre-condition:** None.
* **Steps:**
  1. At the Student ID prompt, press **Enter** without typing anything.
  2. After logging in at the Main Menu (`1–7`), enter `abc`.
  3. At the Main Menu, enter `9`.
* **Expected Result:**
  * Empty ID prints: `ID cannot be empty.` and re-prompts.
  * `abc` and `9` both print: `Please enter a number between 1 and 7.` without crashing.

---

### 2. Question Bank & Session Filtering

#### TC-04: Adding a Valid Custom Question
* **Objective:** Ensure user-added questions are saved to `questions.txt` without corrupting existing records.
* **Pre-condition:** Logged in at the Main Menu with 24 default questions loaded.
* **Steps:**
  1. Select option **`5`** *(Add a Question to the Bank)*.
  2. Enter Subject: `Computer Science` | Topic: `Pointers` | Difficulty: `2`
  3. Enter Question: `What is the dereference operator in C?`
  4. Enter Options — A: `&` | B: `*` | C: `->` | D: `.`
  5. Enter Correct Option: `2`
* **Expected Result:**
  * Displays: `Question added successfully. Total questions: 25`.
  * `questions.txt` is updated cleanly with the 9 new sequential lines.

#### TC-05: Rejecting an Incomplete Question
* **Objective:** Prevent empty or broken questions from being saved to the question bank.
* **Pre-condition:** Logged in at the Main Menu (25 questions in bank).
* **Steps:**
  1. Select option **`5`** *(Add a Question to the Bank)*.
  2. Leave **Subject** empty and press **Enter** *(or fill Subject/Topic and leave Option B empty)*.
* **Expected Result:**
  * Displays: `Subject and topic cannot be empty.` *(or `Option cannot be empty. Question not added.`)*.
  * Total question count remains **`25`**.

#### TC-06: No Matching Questions Filter
* **Objective:** Confirm the program handles empty question pools gracefully.
* **Pre-condition:** Only the `Pointers` question added in TC-04 (Difficulty `2`) exists.
* **Steps:**
  1. Select option **`1`** *(Practice Mode)*.
  2. Choose `Computer Science` → `Pointers` → Difficulty `3` *(Hard)*.
* **Expected Result:**
  * Displays: `No questions match that choice. Try another difficulty/topic or add questions from the main menu.` and returns to the Main Menu.

---

### 3. Practice & Quiz Modes

#### TC-07: Practice Mode — Invalid Input, Lowercase Answer & Quit
* **Objective:** Verify answer validation, case-insensitivity (`toupper()`), instant feedback, and early exit (`Q`).
* **Pre-condition:** Logged in at the Main Menu.
* **Steps:**
  1. Select option **`1`** *(Practice Mode)*.
  2. Choose `Math` → `Algebra` → `1` *(Easy)*.
  3. On Question 1, enter invalid input: `Z`.
  4. When re-prompted, enter lowercase: `c`.
  5. On Question 2, enter: `Q`.
* **Expected Result:**
  * `Z` prints: `Invalid input.` and re-prompts.
  * Lowercase `c` is accepted as `C` and immediately displays feedback (`Correct!` or `Wrong. Correct answer: ...`).
  * `Q` exits Practice Mode cleanly and prints: `Practice finished: X correct out of 1 answered.`.

#### TC-08: Quiz Mode — Quit Blocked & Perfect Score (100%)
* **Objective:** Verify that quitting is disabled in Quiz Mode, scoring/remarks are accurate, and files are updated.
* **Pre-condition:** Logged in at the Main Menu.
* **Steps:**
  1. Select option **`2`** *(Quiz Mode)*.
  2. Choose `Computer Science` → `C Basics` → `4` *(Mixed)*.
  3. Number of questions: `2`.
  4. On Question 1, enter `Q`.
  5. Answer both questions correctly.
* **Expected Result:**
  * `Q` prints: `Invalid input.` (cannot quit mid-quiz).
  * Displays `Score: 2 / 2`, `Percentage: 100.00%`, and `Remark: Excellent work!`.
  * Appends 9 lines to `results.txt` and 5 lines to `topicstats.txt`.

#### TC-09: Quiz Mode — Skip (`S`) & Low Score (0%)
* **Objective:** Verify skipping a question in a quiz awards 0 marks and triggers the lowest remark tier.
* **Pre-condition:** Logged in at the Main Menu.
* **Steps:**
  1. Select option **`2`** *(Quiz Mode)*.
  2. Choose `Math` → `Geometry` → `1` *(Easy)*.
  3. Number of questions: `1`.
  4. Enter `S` to skip the question.
* **Expected Result:**
  * No feedback is shown during the quiz.
  * Displays `Score: 0 / 1`, `Percentage: 0.00%`, and `Remark: Needs improvement. Review the weak topics.`.

---

### 4. Performance Analysis, History & Multi-User Isolation

#### TC-10: Performance Analysis (`STRONG`, `WEAK` & Summary)
* **Objective:** Verify topic aggregation, categorization thresholds (`>= 70%` STRONG, `< 50%` WEAK), and best/worst summary.
* **Pre-condition:** `STU001` has completed TC-08 (`C Basics`: 2/2) and TC-09 (`Geometry`: 0/1).
* **Steps:**
  1. Select option **`3`** *(Performance Analysis)*.
* **Expected Result:**
  * Prints a formatted table showing `Subject`, `Topic`, `Correct`, `Percent`, and `Level`.
  * `C Basics` shows `2/2`, `100.0%`, **`STRONG`**.
  * `Geometry` shows `0/1`, `0.0%`, **`WEAK`**.
  * Displays `Strongest topic: C Basics (Computer Science) - 100.0%` and `Weakest topic: Geometry (Math) - 0.0%`.

#### TC-11: View Past Results
* **Objective:** Confirm past quiz summaries are loaded and displayed accurately from `results.txt`.
* **Pre-condition:** `STU001` has completed TC-08 and TC-09.
* **Steps:**
  1. Select option **`4`** *(View Past Results)*.
* **Expected Result:**
  * Displays a formatted table containing `Date`, `Subject`, `Topic`, `Level`, `Score`, and `Percent` for both quizzes (`2/2` and `0/1`).

#### TC-12: Switch Student & Data Isolation
* **Objective:** Ensure one student cannot view another student's quiz history or performance stats.
* **Pre-condition:** `STU001` has saved quiz data in `results.txt` and `topicstats.txt`.
* **Steps:**
  1. Select option **`6`** *(Switch Student)*.
  2. Register a new student — ID: `STU002` | Name: `Alex`.
  3. Select option **`3`** *(Performance Analysis)*.
  4. Select option **`4`** *(View Past Results)*.
* **Expected Result:**
  * Option `3` prints: `No quiz data for you yet. Take a quiz first!`.
  * Option `4` prints: `You have no saved quiz results yet.`.
