# Introduction
This is the final milestone report for our group project, group bounswe2024group5. We are a group of dedicated students of CmpE451, committed to building an English Learning app, Quizzard, that features posting and solving quizzes, and interacting with other language learners in the forums.

Our team members that have contributed to the project:
* [ARINÇ DEMİR](https://github.com/bounswe/bounswe2024group5/wiki/Ar%C4%B1n%C3%A7-Demir)
* [ASUDE EBRAR KIZILOĞLU](https://github.com/bounswe/bounswe2024group5/wiki/Asude-Ebrar-K%C4%B1z%C4%B1lo%C4%9Flu)
* [HALİL UTKU ÇELİK](https://github.com/bounswe/bounswe2024group5/wiki/Halil-Utku-%C3%87elik)
* [ÖZGÜR DENİZ DEMİR](https://github.com/bounswe/bounswe2024group5/wiki/%C3%96zg%C3%BCr-Deniz-Demir)
* [RAMAZAN ONUR ACAR](https://github.com/bounswe/bounswe2024group5/wiki/Ramazan-Onur-Acar)
* [SEMİH YILMAZ](https://github.com/bounswe/bounswe2024group5/wiki/Semih-Y%C4%B1lmaz)
* [SÜLEYMAN EMİR TAŞAN](https://github.com/bounswe/bounswe2024group5/wiki/S%C3%BCleyman-Emir-Ta%C5%9Fan)
* [FAHREDDİN ÖZCAN](https://github.com/bounswe/bounswe2024group5/wiki/Fahreddin-%C3%96zcan)

*** 

<details>
  <summary>Table of Contents</summary>

- [1. Executive Summary](#1-executive-summary)
  * [1.1 Project Description](#11-project-description)
  * [1.2 Project Status](#12-project-status)
  * [1.3 Final Release Notes](#13-final-release-notes)
  * [1.4 Changes Made Since Last Milestone](#14-changes-made-since-last-milestone)
  * [1.5 Reflections on our Final Milestone Demo](#15-reflections-on-our-final-milestone-demo)
  * [1.6 Reflections on our Development Process](#16-reflections-on-our-development-process)
  * [1.7 Known Issues](#17-known-issues)
- [2. Addressed Requirements](#2-addressed-requirements)
- [3. Progress Based on Teamwork](#3-progress-based-on-teamwork)
- [4. Individual Contributions](#4-individual-contributions)
  * [4.1 ARINÇ DEMİR](#41-ARINÇ-DEMİR)
  * [4.2 ASUDE EBRAR KIZILOĞLU](#42-ASUDE-EBRAR-KIZILOĞLU)
  * [4.3 FAHREDDİN ÖZCAN](#43-FAHREDDİN-ÖZCAN)
  * [4.4 HALİL UTKU ÇELİK](#44-HALİL-UTKU-ÇELİK)
  * [4.4 ÖZGÜR DENİZ DEMİR](#44-ÖZGÜR-DENİZ-DEMİR)
  * [4.6 RAMAZAN ONUR ACAR](#46-Ramazan-Onur-Acar)
  * [4.7 SEMİH YILMAZ](#47-SEMİH-YILMAZ)
  * [4.8 SÜLEYMAN EMİR TAŞAN](#48-SÜLEYMAN-EMİR-TAŞAN)
- [5. Deliverables](#5-deliverables)
  * [5.1 User Manual](#51-user-manual)
  * [5.2 System Manual](#52-system-manual)
  * [5.3 Software Requirements Specification](#53-Software-requirements-specification)
  * [5.4 Software design documents](#54-software-design-documents)
  * [5.5 User scenarios and mockups](#55-user-scenarios-and-mockups)
  * [5.6 Project plan](#56-Project-plan)
- [6. Unit Tests](#6-unit-tests)
</details>

# 1. Executive Summary 

## 1.1 Project Description
Quizzard is a language learning platform for Turkish speakers. It helps users acquire new vocabulary words by create and solve quizzes. Quizzes contain questions that are designed to help users commit new words to their long-term memory by matching words to their translations or meanings.

Users can either solve quizzes that they themselves have created or quizzes created by other users. This enables a community of language learners help each other through their learning journey. But quiz sharing isn't the only mechanism through which users can help each other. They can also answer questions related to specific words that are asked by other users on the forum.

Forum posts are also integrated with the quizzes, so that when the user solves a quiz question about the word "X", they can view the forum posts that are related to the word "X" in the same page, without ever needing to leave the quiz page.

Overall, Quizzard's quiz and forum features are the main drivers of language advancement for Turkish speaking individuals in our project.

## 1.2 Project Status

<!-- Provide a summary of your project status.
Explain the status of the deliverables. -->

During this last month, sinse Milestone 2, we implemented the features requested by our customer. 

- hint images in quiz solving, from Wikidata 
- personalized quiz recommentdations (similar difficulty level quizzes)
- prevent gaining points from the same quiz over and over again
- displaying only one completed quiz attempt for each quiz in profile
- adding the ELO-CEFR conversion table

In the previous milestone report, we mentioned the following points on our plan for completing the project:

1. Fixing the existing bugs
2. Test coverage
3. Feature Additions
* Image suggestions from wikidata for quiz words
* CRUD operations on quizzes, such as quiz update and deletion.
* Quiz upvote and question favourite features.
* Improvements in the difficulty algorithm (cefr-elo mapping)
* Improvements in the user level detection and score gain algorithm
* Follow action, followers and feed implementation etc.


We also finished implementing profile pages in both clients, as well as following logic.

We also implemented a fully new page: leaderboard.

In terms of UI/UX, ..... We also worked to make the UI for both clients similar to each other to keep consistent UI for our app. ...


## 1.3 Final Release Notes

<!-- Provide final release notes. -->

???


## 1.4 Changes Made Since Last Milestone

<!-- Describe any changes your team has made or planned based on previous milestones to improve the development process. Explain how those changes impacted the overall project. -->

???

## 1.5 Reflections on our Final Milestone Demo

<!-- Provide reflections related to your Final Milestone Demo, including lessons learned. -->

- We followed a teacher-student scenario in our presentation.
- they loved the UI.
- they were particularly interested in the correct and wrong answers suggestions in quiz solving. 
- Suzan Hoca tried our app on her mobile as well. 

## 1.6 Reflections on our Development Process

<!-- Describe what could have been done differently at the start of the project to finalize it, with reasons. -->

???

## 1.7 Known Issues

Hoca, bir eksik varsa mutlaka yazin customer'in kendi basina fark etmesi daha kotu olur demisti. 
benim aklima gelenler:
* Like a question and then create a quiz from it then if you like the same question you will be liked it twice.
* Mobil image upload only with very small images
* Mobil reply date format different
* Web tab change resets everything
* Web profile sections are not clickable
* Mobile app occasionally gives some errors due to poor network (but still displays the needed pages).


*** 

# 2 Addressed Requirements

The status of requirements is updated at their [page](https://github.com/bounswe/bounswe2024group5/wiki/Requirements). The emojis symbolize three different state:

* ✅ is for requirements that we finished implementing it.
* ⚠️ is for requirements that we have started working on but not finished.
* ❌ is for requirements that we have not started.

***

# 3. Progress Based on Teamwork

<!-- A summary of work performed by each team member (in tabular format). The reported work must be consistent with the individual reports.
* Status of Requirements: Progress according to requirements (not started, in progress, or completed). Completed means implemented, tested, documented, and deployed.

* API Endpoints: 
    * The API documentation.   
    * Link to the API.
    * Three examples of API calls corresponding to core functionality, with instructions to access them. All information needed to replicate the calls must be provided (e.g., required parameter values). Postman collections may be shared.)

* UI / UX:
    * Links to the code in the project repository for each user interface design.
    * Screenshots of all implemented web and mobile interfaces.
    * Previously submitted interfaces can be reused with new additions appended.

* Standards: Explain the work completed towards applying W3C standards.
* Scenarios: Provide a scenario encompassing all core functionalities of your project. Describe in detail the features and work completed to realize this scenario.

-->

| Team Member | Status of Requirements | API Endpoints | UI / UX | Standards | Scenarios |
|----|----|----|----|----|----|
| [ARINÇ DEMİR](https://github.com/bounswe/bounswe2024group5/wiki/Ar%C4%B1n%C3%A7-Demir) | | | | | |
| [ASUDE EBRAR KIZILOĞLU](https://github.com/bounswe/bounswe2024group5/wiki/Asude-Ebrar-K%C4%B1z%C4%B1lo%C4%9Flu) | | | | | |
| [HALİL UTKU ÇELİK](https://github.com/bounswe/bounswe2024group5/wiki/Halil-Utku-%C3%87elik) | | | | | |
| [ÖZGÜR DENİZ DEMİR](https://github.com/bounswe/bounswe2024group5/wiki/%C3%96zg%C3%BCr-Deniz-Demir) | | | | | |
| [RAMAZAN ONUR ACAR](https://github.com/bounswe/bounswe2024group5/wiki/Ramazan-Onur-Acar) | | | | | |
| [SEMİH YILMAZ](https://github.com/bounswe/bounswe2024group5/wiki/Semih-Y%C4%B1lmaz) | | | | | |
| [SÜLEYMAN EMİR TAŞAN](https://github.com/bounswe/bounswe2024group5/wiki/S%C3%BCleyman-Emir-Ta%C5%9Fan) | | | | | |
| [FAHREDDİN ÖZCAN](https://github.com/bounswe/bounswe2024group5/wiki/Fahreddin-%C3%96zcan) | | | | | |


***

# 4. Individual Contributions

<!---
Each member must add a section to the group report, including hyperlinks and references to
their work on GitHub. This section must highlight personal contributions to the project and align
with software engineering concepts.

Required Format:
* Member: Name, group, and subgroup (e.g., backend, frontend, Android).
* Responsibilities: Overall description of assigned responsibilities.
* Main Contributions: Description of personal contributions to the project, including:
    * Code-Related Significant Issues: Issues contributing to the code base
demonstrated during the demo.
    * Management-Related Significant Issues: Issues contributing to the management of the software project.
* Pull Requests: Personal pull requests.
* Unit Tests: All unit tests written personally.
* Additional Information: Further relevant information about contributions (optional).
-->

## 4.1 [ARINÇ DEMİR](https://github.com/bounswe/bounswe2024group5/wiki/Ar%C4%B1n%C3%A7-Demir)


## 4.2 [ASUDE EBRAR KIZILOĞLU](https://github.com/bounswe/bounswe2024group5/wiki/Asude-Ebrar-K%C4%B1z%C4%B1lo%C4%9Flu)



## 4.3 [FAHREDDİN ÖZCAN](https://github.com/bounswe/bounswe2024group5/wiki/Fahreddin-%C3%96zcan)


## 4.4 [HALİL UTKU ÇELİK](https://github.com/bounswe/bounswe2024group5/wiki/Halil-Utku-%C3%87elik)



## 4.5 [ÖZGÜR DENİZ DEMİR](https://github.com/bounswe/bounswe2024group5/wiki/%C3%96zg%C3%BCr-Deniz-Demir)


## 4.6 [RAMAZAN ONUR ACAR](https://github.com/bounswe/bounswe2024group5/wiki/Ramazan-Onur-Acar)



## 4.7 [SEMİH YILMAZ](https://github.com/bounswe/bounswe2024group5/wiki/Semih-Y%C4%B1lmaz)


## 4.8 [SÜLEYMAN EMİR TAŞAN](https://github.com/bounswe/bounswe2024group5/wiki/S%C3%BCleyman-Emir-Ta%C5%9Fan)

# 5. Deliverables

## 5.1 User Manual

<!--- User Manual: Instructions for using the system. -->

## 5.2 System Manual

<!--- System Manual: System requirements and installation instructions for the web and mobile applications, including Docker installation. For mobile applications, include instructions for emulator usage. -->

## 5.3 Software Requirements Specification

## 5.4 Software design documents

## 5.5 User scenarios and mockups

## 5.6 Project plan

# 6. Unit Tests


# Main Authors
[Deniz](https://github.com/bounswe/bounswe2024group5/wiki/%C3%96zg%C3%BCr-Deniz-Demir), [Ebrar](https://github.com/bounswe/bounswe2024group5/wiki/Asude-Ebrar-K%C4%B1z%C4%B1lo%C4%9Flu), [Semih](https://github.com/bounswe/bounswe2024group5/wiki/Semih-Y%C4%B1lmaz), [Süleyman](https://github.com/bounswe/bounswe2024group5/wiki/S%C3%BCleyman-Emir-Ta%C5%9Fan)
