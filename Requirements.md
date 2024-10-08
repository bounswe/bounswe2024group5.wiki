# Glossary
- **User**: A person who uses the application with the intention of interacting with various features.
- **System**: The underlying set of functionalities that allow users to interact with the app.
- **Register**: The process of creating an account on our platform. This will allow users to interact with the app.
- **Login**: The initial authentication step where the user provides the necessary credentials to gain access to the app.
- **Post**: User-generated, music-related content, which can be text, image, or video.
- **Feed**: A stream of music-related posts from users' followed tags and users that the user sees after logging into the app as their home page.
- **Tags**: Keywords that are associated with posts. Tags simplify the filtering process.
- **Like**: A feature that allows the user to mark a post with his or her appreciation. This feature also allows the system to prepare various personalized experiences.
- **Follow**: A feature that keeps the user up to date on the latest posts from the followed tag or user.
- **Search**: A tool within the app that allows users to find their interested tags or accounts. This tool functions the same way that semantic browsers do. This tool uses the Wikidata API for external data.
- **Profile**: A user's personal page that displays their shared contents and public information.

# 1. Functional Requirements
 
## 1.1. User Requirements
<details><summary>1.1.1. Account Requirements</summary><blockquote>

- 1.1.1.1 The user shall be able to create an account with a unique username.

- 1.1.1.2 The user shall be able to change their publicly available profile name.

- 1.1.1.3 The user shall be able to change their publicly available profile picture.

- 1.1.1.4 The user shall be able to set their supposed English proficiency level (e.g., beginner, intermediate, advanced).

- 1.1.1.5 The user shall be able to track the accumulated points of their account.

- 1.1.1.6 The user shall be able to see their quiz history of their account.

- 1.1.1.7 The user shall be able to see the created quizzes of their account.

- 1.1.1.8 The user shall be able to change their account's changeable details from the profile details page.

- 1.1.1.9 The user shall be able to see their favorite questions in their profile page.

</blockquote>
</details>
<details><summary>1.1.2. Registration and Login Requirements</summary><blockquote>

- 1.1.2.1 The user shall be able to register to the system with the following pieces of information: username, name, e-mail, password, and English proficiency level.

- 1.1.2.2 The user shall be able to change their passwords, either through the old password or through account recovery with e-mails.

- 1.1.2.3 The user shall be able to log in with their username/e-mail and password.

</blockquote>
</details>

<details><summary>1.1.3. Quiz Requirements</summary><blockquote>
<details><summary>1.1.3.1 Quiz Generation Requirements</summary><blockquote>

- 1.1.3.1.1 Users shall be able to create their own quizzes and share them with others.

- 1.1.3.1.2 Users shall be able to add their favorited questions to their quizzes.

- 1.1.3.1.3 Users shall be able to create a quiz by clicking the create quiz button.

- 1.1.3.1.4 Users shall be able to add a question by clicking a "+" button.

- 1.1.3.1.5 Users shall be able to select a question from their favorite questions.

- 1.1.3.1.6 Users shall be able to select from the 3 question types.

- 1.1.3.1.7 Users shall be able to type a question "word" to the appeared text space.

- 1.1.3.1.8 Users shall be able to select the answer to the question using the dropdown menu that appears.

- 1.1.3.1.9 Users shall be able to leave the wrong answers for the system to figure out.

- 1.1.3.1.10 Users shall be able to manually type the wrong answers by ticking the "custom answers" button.

</blockquote>
</details>
<details><summary>1.1.3.2 Quiz Solving Requirements</summary><blockquote>

- 1.1.3.2.1 Users shall accumulate points by completing quizzes.

- 1.1.3.2.2 Users shall be able to solve quizzes created by other users or themselves.

- 1.1.3.2.3 Users shall be able to view quizzes created by other users that fit their proficiency level.

- 1.1.3.2.4 Users shall be able to see the body of the question and the answer options.

- 1.1.3.2.5 Users shall be able to select one of the options.

- 1.1.3.2.6 Users shall be able to see the solution after they answer their question.

- 1.1.3.2.7 Users shall be able to see the statistics(number of right and wrong answers) and outcomes(point increase) of the quiz after they are finished.
</blockquote>
</details>




</blockquote>
</details>

</details>
<details><summary>1.1.4. User Interaction Requirements</summary><blockquote>

- 1.1.4.1 Users shall be able to see other users' profiles, including their created quizzes and points.

- 1.1.4.2 Users shall be able to share their created quizzes with other users.

- 1.1.4.3 Users shall be able to view leaderboards or rankings based on accumulated points within their proficiency group.

</blockquote>
</details>
<details><summary>1.1.5. Forum Requirements</summary><blockquote>

- 1.1.5.1 Users shall be able to create forum posts to ask questions about English words or language learning.

- 1.1.5.2 Users shall be able to reply to forum posts and engage in discussions.

- 1.1.5.3 Users shall be required to link their questions to relevant entries in Lexvo.

</blockquote>
</details>
</blockquote></details>

## 1.2. System Requirements
<details><summary>1.2.1 Word/Quiz Requirements</summary><blockquote>

- 1.2.1.1 The creation of quizzes shall utilize linked data sources to get senses and translations.
- 1.2.1.2 The quiz questions shall be in one of the multiple formats:
    - 1.2.1.2.1 matching an English word with its Turkish counterpart.
    - 1.2.1.2.2 matching a Turkish word with its English counterpart.
    - 1.2.1.2.3 matching an English word with a sense out of choices.
- 1.2.1.3 The system shall have a mechanism to determine the difficulty level of any word.
- 1.2.1.4 The system shall calculate the difficulty level of quizzes by averaging the difficulty of each word.
- 1.2.1.5 The quizzes shall be created by giving a list of words.
- 1.2.1.6 The system shall keep the difficulty levels, definitions, translations, synonyms, antonyms, words with similar meanings, categories of words.


</blockquote>
</details>

<details><summary>1.2.2 Search Requirements</summary><blockquote>

- 1.2.2.1 The system shall implement both semantic search and basic text search.

- 1.2.2.2 The system shall allow users to search for words.
    - 1.2.2.2.2 The system shall show users definitions, translations, synonyms, antonyms, words with similar meanings, categories of the word, and example usages of the word as a result of the search. 

- 1.2.2.3 The system shall allow users to search for other quizzes.
   
    - 1.2.2.3.1 The system shall show users the most popular quizzes according to search parameters.

- 1.2.2.4 The system shall allow users to search for categories.

- 1.2.2.5 The system shall allow users to use Turkish meanings to find an English word.

- 1.2.2.6 The system shall retain the previous searches of users who have the necessary permissions.
   
    - 1.2.2.6.1 The system shall allow users to delete their previous searches upon request.

- 1.2.2.7 The system shall contain all of the above-written items in a separate search page.

</blockquote>
</details>

<details><summary>1.2.3 Feed Requirements</summary><blockquote>

- 1.2.3.1 The system shall suggest previously created quizzes to users based on the results of quizzes they have previously solved.

- 1.2.3.2 The feed page shall refresh automatically to show the other quizzes.

- 1.2.3.3 The feed page shall have a scroll feature to show other related quizzes.

- 1.2.3.4 Users shall be able to manually refresh the feed page for real-time updates.



</blockquote>
</details>




</details>
</details>

# 2. Functional Requirements


<details><summary>2.1 Compatibility</summary><blockquote>

- 2.1.1 The web app shall be compatible with the web browsers Chrome, Firefox, Safari, Edge and Opera.
- 2.1.2 The mobile app shall be adaptable to various screen sizes and orientations, including smartphones and tablets.
- 2.1.3 The mobile app for Apple devices shall be compatible with IOS 15 and up.
- 2.1.4 The mobile app for Android devices shall be compatible with Android 9 and up.

</blockquote></details>

<details><summary>2.2 Performance and Reliability</summary><blockquote>

- 2.2.1 The app shall load within 3 seconds when it is first opened.
- 2.2.2 The server shall be up and responsive for the 99% of a month.
- 2.2.3 The app shall support up to 1000 concurrent users during peak usage periods.
- 2.2.4 The backend shall be horizontally scalable so that if the number of users go up, it is easy to add more servers.

</blockquote></details>

<details><summary>2.3 User Friendliness</summary><blockquote>

- 2.3.1 The app shall provide user support channels such as FAQ.
- 2.3.2 The app shall have an intuitive and user-friendly interface.
- 2.3.3 The app shall enforce community guidelines to enforce positive interactions.

</blockquote></details>

<details><summary>2.4 Data & Privacy</summary><blockquote>

- 2.4.1 The app shall provide users with privacy controls so that they can choose what information can be seen to whom.
- 2.4.2 The app shall comply with the data protection laws GDPR and KVKK.
- 2.4.3 User data shall be encrypted when transferring in order to protect it from unauthorized access.
- 2.4.4 The backend shall regularly back up user data to prevent data loss in case of system failures.

</blockquote>
</details>

</details>