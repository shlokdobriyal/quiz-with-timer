# Quiz Master — Java Swing Edition

A desktop Java quiz application converted from a self-contained HTML/JavaScript file.  
Built with **Java Swing**, it features a timed 10-question multiple-choice quiz, answer review, and a persistent leaderboard saved locally to disk.

---

## Features

- 10 Java-topic multiple choice questions
- 15-second countdown timer per question with colour-coded urgency
- Answer reveal (correct / wrong / skipped) after each question
- Score summary with ratings (Perfect, Excellent, Good Job, etc.)
- Full answer review after quiz completion
- Leaderboard persisted to `quiz_leaderboard.csv`
- Top-20 ranking table with your rank highlighted
- Clear all scores option

---

## Project Structure

```
QuizMaster/
├── Question.java       # Data model for a single quiz question
├── QuizData.java       # All 10 hardcoded questions
├── QuizEngine.java     # Core quiz logic (state machine, timer, scoring)
├── ScoreEntry.java     # Leaderboard entry model + CSV serialization
├── Leaderboard.java    # Load / save / clear scores via CSV file
└── QuizApp.java        # Swing UI — Login, Quiz, Result, Leaderboard screens
```

---

## Requirements

- Java 11 or later (Java 21 recommended)
- No external libraries — uses only the Java standard library and Swing

---

## How to Run

### 1. Compile

```bash
javac *.java
```

### 2. Run

```bash
java QuizApp
```

---

## Screen Flow

```
Login Screen
    └── Enter name → Start Quiz
            │
            ▼
    Quiz Screen (Q1–Q10)
        • Select an option (A / B / C / D)
        • Timer counts down 15s; auto-advances on timeout
        • Click Next → or Submit ✓ on last question
            │
            ▼
    Result Screen
        • Score, percentage, rating
        • Per-question answer review
        • View Leaderboard or Play Again
            │
            ▼
    Leaderboard Screen
        • Your rank banner
        • Top-20 table sorted by % then raw score
        • Option to clear all scores
```

---

## File Descriptions

### `Question.java`
Holds a single question — its text, four option strings, and the index of the correct answer.

### `QuizData.java`
A static factory that returns all 10 `Question` objects. Topics covered:
JVM, OOP principles, Java keywords, data types, Swing, and Collections.

### `QuizEngine.java`
The pure logic layer — no UI code. Implements a state machine:

| State | Meaning |
|---|---|
| `IDLE` | Before the quiz starts |
| `QUESTION` | Timer running, awaiting answer |
| `REVEALED` | Answer shown, awaiting next |
| `FINISHED` | All questions done |

Fires callbacks to `EngineListener` so the UI stays decoupled from logic.

### `ScoreEntry.java`
Represents one completed attempt. Stores player name, score, total, percentage, and date.  
Includes `toCsv()` and `fromCsv()` for disk persistence.

### `Leaderboard.java`
Reads and writes `quiz_leaderboard.csv` in the working directory.  
Keeps entries sorted by percentage descending, then raw score descending.

### `QuizApp.java`
Main Swing application (`JFrame`). Manages four screens via `CardLayout`:
- **Login** — name entry and validation
- **Quiz** — question card, option buttons, progress bar, timer bar
- **Result** — hero score, stats row, per-question review list
- **Leaderboard** — rank banner, scrollable top-20 table

---

## Leaderboard Storage

Scores are saved automatically after each completed quiz to:

```
quiz_leaderboard.csv   (created in the directory you run the app from)
```

CSV format per line:
```
PlayerName,score,total,percentage,date
```

Example:
```
Alice,9,10,90,2025-04-23
Bob,7,10,70,2025-04-23
```

---

## Mapping: HTML → Java

| Original JavaScript | Java Equivalent |
|---|---|
| `QS` array | `QuizData.getQuestions()` |
| `startQuiz()` | `QuizEngine.startQuiz()` |
| `loadQ()` | `QuizEngine.loadCurrentQuestion()` |
| `pick(i)` | `QuizEngine.pickAnswer(i)` |
| `tick()` | `QuizEngine.tick()` (driven by `javax.swing.Timer`) |
| `reveal()` | `QuizEngine.reveal()` |
| `finishQuiz()` | `QuizEngine.finishQuiz()` |
| `getScores()` / `saveScore()` / `clearScores()` | `Leaderboard.getAllScores()` / `addScore()` / `clearAll()` |
| `window.storage` (browser) | `quiz_leaderboard.csv` (local disk) |
| HTML screens (`s-login`, `s-quiz`, etc.) | `CardLayout` panels in `QuizApp` |

---

## License

This project is for educational use. Feel free to extend it — add new question sets, categories, difficulty levels, or a database backend.
