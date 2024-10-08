# **Lab Report #[NUMBER]**

📆 **Date**: 01/10/2024 15:00

### 🧑🏼‍💻 Participants
* -[x] Arınç Demir
* -[x] A. Ebrar Kızıloğlu
* -[x] Özgür Deniz Demir
* -[x] Ramazan Onur Acar
* -[x] Süleyman Emir Taşan
* -[x] Utku Çelik
* -[x] Semih Yılmaz
* -[x] Fahreddin Özcan

***
### Introduction
We are the Group 5 taking the Cmpe 451 course this semester. Our project is on an English learning platform for Turkish speakers. This is the report on what we have completed during the Lab 3.

***
### 🎯 Lab Objectives
* Creating a requirements document
* Creating scenario mockups
* Agreeing on the requirements

***
### 💬 Discussion
- Question Structure
  - Three types of questions were defined:
    1. A word with 4 answer options
    2. A word with 4 sentences, one corresponding to the correct answer
    3. A Turkish word with 4 options (for English translations)
  - Wrong answers should be generated randomly from a pool of options (let's say 10)

- Question Creation Process
  - Questions are not always the same in all quizzes
  - Question type selection is based on individual questions, not the overall quiz
  - Users can input all variables (word, answers, etc.) or just the word and select the correct answer

- Question Creation Flow
  1. User chooses question type
  2. User types in an English or Turkish word
  3. 4 answer options appear, first one being correct and in a multiple-select dropdown
  4. User selects one translation, wrong answers are generated per word
  5. User can edit wrong answers
  6. User sends it back to the API

- Language Direction
  - The platform will support both English to Turkish and Turkish to English questions
  - This approach targets beginners who want to learn Turkish word origins as well

### ⚙️ Works Done and to be Completed

Task        | Responsible        | Issues  |
 ------------| ------------------ | ------- |
| Finalize User Requirements | Arınç Demir, Fahreddin Özcan | [#270](https://github.com/bounswe/bounswe2024group5/issues/270)|
| Finalize System Requirements| Süleyman Emir Taşan, Semih Yılmaz |[#268](https://github.com/bounswe/bounswe2024group5/issues/268) |
| Initialize frontend application | Özgür Deniz Demir, Fahreddin Özcan | [#274](https://github.com/bounswe/bounswe2024group5/issues/274)|
| Create Mockup Designs | Asude Ebrar Kızıloğlu, Özgür Deniz Demir, Arınç Demir, Fahreddin Özcan | [#283](https://github.com/bounswe/bounswe2024group5/issues/283) |
| Write use scenarios | Ramazan Onur Acar, Utku Çelik| [282](https://github.com/bounswe/bounswe2024group5/issues/282)|

### Requirements
[wiki link](https://github.com/bounswe/bounswe2024group5/wiki/Requirements)
### Mockups
[wiki link](https://github.com/bounswe/bounswe2024group5/wiki/451-Mock%E2%80%90ups)
### User scenarios
[scenario 1](https://github.com/bounswe/bounswe2024group5/wiki/User-Scenario-1-%E2%80%90-Quiz-Generation)

[scenario 2](https://github.com/bounswe/bounswe2024group5/wiki/User-Scenario-2-%E2%80%90-Find-Quiz-from-the-Forum)