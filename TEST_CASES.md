SmartLearn System – Upgraded Test Cases (12 Total)
Test Case 1: First-Time Setup & New Student Registration
What it tests: Automatic creation of questions.txt and students.txt, plus space trimming.

Pre-condition: Delete any existing .txt files (questions.txt, students.txt, results.txt, topicstats.txt).

Steps:

Run the program (./smartlearn).

Enter Student ID: STU001 (with spaces before and after).

Enter Student Name: Ragib Sindid Priam.

Expected Result:

Prints "Question bank created with 24 sample questions." and creates questions.txt.

Spaces are trimmed so the ID is saved as STU001 in students.txt.

Prints "Profile created. Welcome, Ragib Sindid Priam!".

Test Case 2: Returning Student Login
What it tests: Reading an existing student from students.txt.

Pre-condition: STU001 exists in students.txt (from TC-1).

Steps:

Close and restart the program (or choose Menu 6. Switch Student).

Enter Student ID: STU001.

Expected Result:

Immediately prints "Welcome back, Ragib Sindid Priam!" without asking for a name again.

Test Case 3: Empty Student ID & Invalid Menu Input
What it tests: Input protection in loginOrRegister() and readNumber().

Steps:

At the Student ID prompt, press Enter without typing anything.

After logging in at the Main Menu (1–7), type abc.

At the Main Menu, type 9.

Expected Result:

Empty ID prints "ID cannot be empty." and asks again.

Typing abc or 9 prints "Please enter a number between 1 and 7." without crashing.

Test Case 4: Adding a Valid Custom Question (Fixed from old TC-2)
What it tests: Adding a question to memory and saving it safely to questions.txt.

Pre-condition: Logged in at Main Menu.

Steps:

Select option 5 (Add a Question to the Bank).

Subject: Computer Science | Topic: Pointers | Difficulty: 2

Question: What is the dereference operator in C?

Option A: & | Option B: * | Option C: -> | Option D: .

Correct option: 2

Expected Result:

Prints "Question added successfully. Total questions: 25".

questions.txt updates cleanly with the 9 lines of the new question.

Test Case 5: Rejecting an Incomplete Question
What it tests: Preventing broken/empty questions from entering questions.txt.

Steps:

Select option 5 (Add a Question to the Bank).

Leave Subject blank and press Enter (or fill Subject/Topic and leave Option B blank).

Expected Result:

Prints "Subject and topic cannot be empty." (or "Option cannot be empty. Question not added.").

Total questions stays 25.

Test Case 6: No Matching Questions Filter
What it tests: Empty pool handling (poolCount == 0) inside prepareSession().

Pre-condition: Only the 1 Pointers question (Difficulty 2) from TC-4 exists.

Steps:

Select option 1 (Practice Mode).

Choose Computer Science → Pointers → Difficulty 3 (Hard).

Expected Result:

Prints "No questions match that choice. Try another difficulty/topic or add questions from the main menu." and returns to the Main Menu cleanly.

Test Case 7: Practice Mode – Invalid Input, Lowercase Answer & Quit
What it tests: Input validation, toupper(), immediate feedback, and early exit (Q).

Steps:

Select option 1 (Practice Mode).

Choose Math → Algebra → 1 (Easy).

On Question 1, enter Z.

When asked again, enter lowercase c.

On Question 2, enter Q.

Expected Result:

Z prints "Invalid input." and re-prompts.

Lowercase c is accepted as C and shows immediate feedback (Correct! or Wrong. Correct answer: ...).

Q exits Practice Mode and prints "Practice finished: X correct out of 1 answered.".

Test Case 8: Quiz Mode – Quit Blocked & Perfect Score (100%)
What it tests: Quiz mode rules (allowQuit = 0), percentage math, remark, and file saving.

Steps:

Select option 2 (Quiz Mode).

Choose Computer Science → C Basics → 4 (Mixed).

Number of questions: 2.

On Question 1, try typing Q.

Answer both questions correctly.

Expected Result:

Typing Q prints "Invalid input." (cannot quit mid-quiz).

Result screen shows Score: 2 / 2, Percentage: 100.00%, and Remark: Excellent work!.

Appends 9 lines to results.txt and 5 lines to topicstats.txt.

Test Case 9: Quiz Mode – Skip (S) & Low Score (0%)
What it tests: Skipping inside a quiz and the lowest remark boundary (< 40%).

Steps:

Select option 2 (Quiz Mode).

Choose Math → Geometry → 1 (Easy).

Number of questions: 1.

Type S to skip the question.

Expected Result:

No feedback is shown during the quiz.

Result screen shows Score: 0 / 1, Percentage: 0.00%, and Remark: Needs improvement. Review the weak topics..

Test Case 10: Performance Analysis – STRONG, WEAK & Summary (Fixed from old TC-5)
What it tests: Reading topicstats.txt, categorizing topics, and finding best/worst topics.

Pre-condition: TC-8 (C Basics: 2/2 = 100%) and TC-9 (Geometry: 0/1 = 0%) are completed.

Steps:

Select option 3 (Performance Analysis).

Expected Result:

Displays a clean table with Subject, Topic, Correct, Percent, and Level.

C Basics shows 2/2, 100.0%, STRONG.

Geometry shows 0/1, 0.0%, WEAK.

Bottom prints Strongest topic: C Basics (Computer Science) - 100.0% and Weakest topic: Geometry (Math) - 0.0%.

Test Case 11: View Past Results
What it tests: Reading results.txt and displaying past quiz history.

Pre-condition: STU001 has completed TC-8 and TC-9.

Steps:

Select option 4 (View Past Results).

Expected Result:

Displays a formatted table showing Date, Subject, Topic, Level, Score, and Percent for both quizzes (2/2 and 0/1).

Test Case 12: Switch Student & Data Privacy (Isolation)
What it tests: Ensuring one student cannot see another student's quiz history or performance.

Pre-condition: STU001 has saved quiz results.

Steps:

Select option 6 (Switch Student).

Enter a new Student ID: STU002 and Name: Alex.

Select option 3 (Performance Analysis).

Select option 4 (View Past Results).

Expected Result:

Option 3 prints "No quiz data for you yet. Take a quiz first!".

Option 4 prints "You have no saved quiz results yet.".
