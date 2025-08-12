# 🧠 Quiz Game – Python Project

## 📌 Project Description

This **Quiz Game** is a terminal-based Python application where users answer a series of true or false questions. The game keeps track of the player's score and provides feedback after each question. It ends once all questions have been answered, displaying the final score.

This project demonstrates core programming concepts such as:

- Object-Oriented Programming (OOP)
- Loops and conditionals
- User input handling
- Data handling using dictionaries and lists

It's perfect for Python beginners looking to strengthen their understanding of classes and basic logic flow.

---

## 💡 Features

- 📝 **Preloaded Questions**: The quiz includes a set of fun and interesting trivia questions.
- ✅ **Answer Checking**: User input is evaluated against the correct answer.
- 🎯 **Score Tracking**: Score updates in real-time after each question.
- 🔁 **Loop Until Completion**: The game continues until all questions have been answered.
- 🧩 **Modular Code Structure**: Organized with separate classes (`Question`, `QuizBrain`) and a data file for scalability.

---

## 🛠️ Technologies Used

- **Language**: Python 3

- **Modules**: None external — uses only built-in Python functionality

- **Files**:
  - `main.py`: Runs the quiz game and manages logic flow
  - `question_model.py`: Contains the `Question` class
  - `quiz_brain.py`: Contains the `QuizBrain` class for managing quiz logic
  - `data.py`: Stores the question bank as a list of dictionaries

---

## 🚀 How the Game Works

1. The game displays a true/false question from the list.
2. The user types in their answer (`True` or `False`).
3. The game checks the answer:
   - If correct, the score increases.
   - If incorrect, the correct answer is shown.
4. The game continues until all questions are answered.
5. The final score is displayed.
