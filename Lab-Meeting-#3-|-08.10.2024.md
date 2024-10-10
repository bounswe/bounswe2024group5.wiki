# **Meeting Notes #3**

📆 **Date**: 08/10/2024 15:00

📍 **Location**: CMPE Building

⌛ **Duration**: 120 minutes

📝 **Moderator**: [Asude Ebrar Kızıloğlu](https://github.com/bounswe/bounswe2024group5/wiki/Asude-Ebrar-K%C4%B1z%C4%B1lo%C4%9Flu)

### 🧑🏼‍💻 Participants
- -[X] Arınç Demir
- -[X] A. Ebrar Kızıloğlu
- -[X] Özgür Deniz Demir
- -[X] Ramazan Onur Acar
- -[X] Süleyman Emir Taşan
- -[X] Utku Çelik
- -[X] Semih Yılmaz
- -[X] Fahreddin Özcan

---

### 💬 Agenda
- Defining question structure and creation process
- Discussing quiz generation and customization
- Decide some key requirements
- Mockup design drafts
- Use case drafts

### 📌 Discussions

--- Question Structure
- Three types of questions were defined:
  1. A word with 4 answer options
  2. A word with 4 sentences, one corresponding to the correct answer
  3. A Turkish word with 4 options (for English translations)
- Wrong answers should be generated randomly from a pool of options (let's say 10)

--- Question Creation Process
- Questions are not always the same in all quizzes
- Question type selection is based on individual questions, not the overall quiz
- Users can input all variables (word, answers, etc.) or just the word and select the correct answer

--- Question Creation Flow
1. User chooses question type
2. User types in an English or Turkish word
3. 4 answer options appear, first one being correct and in a multiple-select dropdown
4. User selects one translation, wrong answers are generated per word
5. User can edit wrong answers
6. User sends it back to the API

--- Language Direction
- The platform will support both English to Turkish and Turkish to English questions
- This approach targets beginners who want to learn Turkish word origins as well

### Key Decisions
- Three main question types were established
- Wrong answers will be randomly generated from a pool of options
- Users will have flexibility in creating questions, from full customization to minimal input
- The platform will support both English to Turkish and Turkish to English learning

### 🎯 Action Items
| Action | Responsible | Issues |
|--------|-------------|--------|
| Finalize User Requirements | Arınç Demir, Fahreddin Özcan | [#270](https://github.com/bounswe/bounswe2024group5/issues/270)|
| Finalize System Requirements| Süleyman Emir Taşan, Semih Yılmaz | [#268](https://github.com/bounswe/bounswe2024group5/issues/268) |
| Initialize frontend application | Özgür Deniz Demir, Fahreddin Özcan | [#274](https://github.com/bounswe/bounswe2024group5/issues/274)|
| Create Mockup Designs | Asude Ebrar Kızıloğlu, Özgür Deniz Demir, Arınç Demir, Fahreddin Özcan | [#283](https://github.com/bounswe/bounswe2024group5/issues/283) |
| Write use scenarios | Ramazan Onur Acar, Utku Çelik| [#282](https://github.com/bounswe/bounswe2024group5/issues/282)|
