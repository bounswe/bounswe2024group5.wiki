# Introduction
This is the thirt milestone report for our group project, group bounswe2024group5. We are a group of enthusiastic students of the CmpE352 Introduction to Software Engineering course, committed to building a semantic information browser on the domain of Music that features posting about music, discovering others' contents, and interacting with other music enthusiasts. Our team members who have contributed to the project:
* [ABDULLAH UMUT HAMZAOĞULLARI](https://github.com/bounswe/bounswe2024group5/wiki/Abdullah-Umut-Hamzao%C4%9Fullar%C4%B1)
* [ARINÇ DEMİR](https://github.com/bounswe/bounswe2024group5/wiki/Ar%C4%B1n%C3%A7-Demir)
* [ASUDE EBRAR KIZILOĞLU](https://github.com/bounswe/bounswe2024group5/wiki/Asude-Ebrar-K%C4%B1z%C4%B1lo%C4%9Flu)
* [GÜNEY YÜKSEL](https://github.com/bounswe/bounswe2024group5/wiki/Güney-Yüksel)
* [HALİL UTKU ÇELİK](https://github.com/bounswe/bounswe2024group5/wiki/Halil-Utku-%C3%87elik)
* [ÖZGÜR DENİZ DEMİR](https://github.com/bounswe/bounswe2024group5/wiki/%C3%96zg%C3%BCr-Deniz-Demir)
* [RAMAZAN ONUR ACAR](https://github.com/bounswe/bounswe2024group5/wiki/Ramazan-Onur-Acar)
* [SEMİH YILMAZ](https://github.com/bounswe/bounswe2024group5/wiki/Semih-Y%C4%B1lmaz)
* [SÜLEYMAN EMİR TAŞAN](https://github.com/bounswe/bounswe2024group5/wiki/S%C3%BCleyman-Emir-Ta%C5%9Fan)

*** 

<details>
  <summary>Table of Contents</summary>

- [1. Executive Summary](#1-executive-summary)
  * [1.1 Project Summary](#11-project-summary)
  * [1.2 Project Status](#12-project-status)
  * [1.3 Links](#13-links)
  * [1.4 Instructions for Building and Deploying Docker Application](#14-instructions-for-building-and-deploying-docker-application)
  * [1.5 Challenges We Addressed](#15-challenges-we-addressed) 
  * [1.6 Lessons We Learned](#16-lessons-we-learned)
- [2. Individual Contributions](#2-individual-contributions)
  * [2.1 RAMAZAN ONUR ACAR](#21-RAMAZAN-ONUR-aCAR)
  * [2.2 HALİL UTKU ÇELİK](#22-HALİL-UTKU-ÇELİK)  
  * [2.3 ARINÇ DEMİR](#23-ARINÇ-DEMİR)
  * [2.4 ÖZGÜR DENİZ DEMİR](#24-ÖZGÜR-DENİZ-DEMİR)
  * [2.5 ABDULLAH UMUT HAMZAOĞULLARI](#25-ABDULLAH-UMUT-HAMZAOĞULLARI)
  * [2.6 ASUDE EBRAR KIZILOĞLU](#26-ASUDE-EBRAR-KIZILOĞLU)
  * [2.7 SÜLEYMAN EMİR TAŞAN](#27-SÜLEYMAN-EMİR-TAŞAN)
  * [2.8 SEMİH YILMAZ](#28-SEMİH-YILMAZ)
  * [2.9 GÜNEY YÜKSEL](#29-GÜNEY-YÜKSEL)
</details>

# 1. Executive Summary

## 1.1 Project Summary
Our project is a music-specific semantic information browser. Our platform, **Melodify**, allows users to share their posts related to music and semantically search for others' content. We utilize the Wikidata API to support our semantic browsing.

The objective is to utilize semantic search to provide a more enhanced search experience to the users in the domain of music. Such an approach not only improves the well-known social media experience but also provides a music-specific platform for music enthusiasts to enjoy without getting exposed to any unrelated/unwanted content.

Users can register to **Melodify**, set up a profile, and post using one of the various post templates given. Users can choose to post about a concert they attended, a musical instrument they are playing, or their favorite song. Through the usage of custom tags, users can enrich their posts and also look for similar content under a tag they like. The users can search for content related to music, see posts and wiki information through semantic search.

To sum up, we build a music-specific semantic information browser, on both the web and mobile, for music enthusiasts to socialize and share their music taste. Currently, the registration, login, create post, search, interact with post, profile and profile settings are implemented. This signifies that the fully functional application is complete. You can read more on the status of the project in the [next section](#12-project-status).

## 1.2 Project Status
Since the submission of the previous milestone, we made progress on our project on several different points. We mostly worked on finishing our web/mobile/back-end application. The teams that we created for these separate tasks have remained the same since we got more experienced in our tasks and became much more efficient.

Currently, the login, registration, semantic search, post creation, post interaction, profile page and profile settings functionalities of our platform are ready for use. We deployed the second version of our app, about which we further elaborated in the [next section](#13-our-code). The users were able to login and register in the previous release. The users can now create posts using a text body, optional custom tags and optional image uploads. The other users can see those posts by the search tool or their feed pages. A user can change some properties of their profile like their profile picture or their display name. The semantic search functionality allows the users to see results that are connected in meaning to their search.
 
In terms of organization, we fill a responsibility assignment matrix for individual contributions. Also, we utilize the [Roadmap view](https://github.com/orgs/bounswe/projects/52/views/4) of Github to visually keep track of our progress. Moreover, we continued to use several tools such as Discord, Whatsapp, and Github to ensure constant communication among us. We held weekly meetings, distributed the tasks among us, and took detailed [meeting notes](https://github.com/bounswe/bounswe2024group5/wiki#-recent-meeting-notes) for good quality documentation. Especially,we held several meetings to discuss the implementation details in both our respective groups and between the groups. Sometimes, we did pair programming during these meetings to maximize our productivity. Jump [here](#19-our-team-management-process) for more on our team management process. 

## 1.3 Links
* Code Repository: [repo](https://github.com/bounswe/bounswe2024group5)
* Release Tag:
* Docker Application:
* APK File:
* Documented API: [swagger](https://editor.swagger.io/?url=https://raw.githubusercontent.com/bounswe/bounswe2024group5/main/doc/api-doc.yml)
* SRS: [wiki page](https://github.com/bounswe/bounswe2024group5/wiki/Requirements)
* Design Diagrams:
   - Use Case: [wiki page](https://github.com/bounswe/bounswe2024group5/wiki/UML-Use%E2%80%90Case-Diagram)
   - Class: [wiki page](https://github.com/bounswe/bounswe2024group5/wiki/Class-Diagram)
   - Sequence: [wiki page](https://github.com/bounswe/bounswe2024group5/wiki/Sequence-Diagrams)
* Project Plan: [wiki page](https://github.com/bounswe/bounswe2024group5/wiki/RAM-(Responsibility-Assignment-Matrix))
* Meeting Notes:
   - General: [#10](https://github.com/bounswe/bounswe2024group5/wiki/Meeting-%2310-%7C-07.05.2024), [#11](https://github.com/bounswe/bounswe2024group5/wiki/Meeting-%2311-%7C-11.05.2024)
   - Mobile: [wiki page](https://github.com/bounswe/bounswe2024group5/wiki/Mobile-Team-Meeting-Notes-(MVP))
   - Front End: [wiki page](https://github.com/bounswe/bounswe2024group5/wiki/Frontend-Meeting-Notes-%232-%7C-07.05.2024)
   - Back End: [wiki page](https://github.com/bounswe/bounswe2024group5/wiki/Back%E2%80%90End-Meeting-Notes)

## 1.4 Instructions for Building and Deploying Docker Application

URL: http://34.118.44.165/

Our application is running on port 80, it does not support HTTPS yet.

To build and deploy the application, run the following command in the main directory of the GitHub repository:
```bash
docker-compose up --build
```

To run the mobile app:
- follow the [instructions](https://github.com/bounswe/bounswe2024group5/blob/main/mobile/instructions.md) in our repo.
- make sure to downgrade to the proper node version `20.5.1` if you encounter the `DeprecationWarning`. 


## 1.5 Challenges We Addressed



## 1.6 Lessons We Learned
Throughout the process of implementing the MVP of our project, we learned:
- how to contribute to a project using Git and Github. We had to use branches and commits effectively to keep consistency between the versions of the code and to work collaboratively with the team members.
- how to create UML diagrams before getting our hands dirty with coding. This helps us organize our code effectively and communicate the way we want our program to function.
- how to create mobile apps using the React Native framework.
- how to use Expo Go, AndroidStudio, and xCode to simulate mobile environments.
- how to connect our front-end code with the back-ends and APIs.
- how to apply the designs we had made through the UML diagrams into implementation. For instance, we applied the content of the class diagram to implement different [types](https://github.com/bounswe/bounswe2024group5/blob/main/mobile/melodify/database/types.ts) in the mobile. 
- how to create a Spring Boot application from zero.
- how to prepare an API Documentation using Swagger.
- what is Bearer token, how it works, how we can use it in our backend, frontend, and mobile app.
- when to use dockerized frontend and when to not in the development phase.
- when to use abstraction when designing the interfaces in React.
- how to work in sync with the backend as the frontend team. 


# 2. Individual Contributions
<!--- Each subsection should include:
         Name of the member (as a heading)
         Descriptions of their individual contributions to the practice application with links to important GitHub issues and wiki pages
         Challenges faced during the design phase and the initial implementation, and solutions or ongoing plans to resolve them 
-->

## 2.1 RAMAZAN ONUR ACAR
Initially, I collaborated with other team members to update and finalize the Use Case diagrams, incorporating valuable feedback and reviews, as outlined in issue [#104](https://github.com/bounswe/bounswe2024group5/issues/104). I engaged in planning activities by learning and initiating the Sequence Diagram, dedicating time to understand its intricacies and implications, as documented in issue [#117](https://github.com/bounswe/bounswe2024group5/issues/117). Additionally, I played a pivotal role in enhancing our project's mobile application, where I initialized the application using Expo and introduced initial pages to enhance its functionality, as detailed in issues [#126](https://github.com/bounswe/bounswe2024group5/issues/126) and [#127](https://github.com/bounswe/bounswe2024group5/issues/127). As our project progressed, I continued to contribute by finalizing the Sequence Diagram, ensuring its completeness and accuracy per issue [#117](https://github.com/bounswe/bounswe2024group5/issues/117). Moreover, I extended the project's functionality by creating a Feed Page and incorporating various types, addressing issues [#134](https://github.com/bounswe/bounswe2024group5/issues/134) and [#135](https://github.com/bounswe/bounswe2024group5/issues/135). Furthermore, I collaborated with the backend team to establish connections and integrate the Create Post Page functionality, tackling issues [#152](https://github.com/bounswe/bounswe2024group5/issues/152) and [#153](https://github.com/bounswe/bounswe2024group5/issues/153). Finally, I dedicated time to address minor bugs in the mobile application, ensuring its smooth operation and user experience, as captured in issue [#158](https://github.com/bounswe/bounswe2024group5/issues/158). Through these concerted efforts, we advanced our project closer to its objectives, contributing to its overall success even though we faced a network error in our apks.

## 2.2 HALİL UTKU ÇELİK
In this milestone, I started by creating a sequence diagram for the follow-unfollow user operations [#124](https://github.com/bounswe/bounswe2024group5/issues/124). Then, Semih and I began the API design [#122](https://github.com/bounswe/bounswe2024group5/issues/122). We defined API paths, request bodies, parameters, and responses. We learned how to use Swagger and used it for API documentation. After the login and register endpoint designs were finalized, I began dockerizing the project [#125](https://github.com/bounswe/bounswe2024group5/issues/125). I created a Dockerfile for the backend and wrote a docker-compose.yml, which also includes a database container, for deployment. Concurrently with the dockerization process, I also began initializing the backend [#141](https://github.com/bounswe/bounswe2024group5/issues/141). After completing these two tasks, we had our backend application template ready, with the ease of implementing endpoints, and a database that starts with `docker-compose up` and can be connected to by the backend. I conducted research on authentication processes and we decided to use JWT authentication with the use of Bearer tokens. Following this decision, I implemented the authentication logic, which affects all current and future endpoints [#163](https://github.com/bounswe/bounswe2024group5/issues/163). Throughout this period, I also reviewed several pull requests and assisted the mobile and frontend teams with backend connections. When we completed the implementation for this milestone, I began working on the deployment [#164](https://github.com/bounswe/bounswe2024group5/issues/164). I created an Nginx configuration file and added it to a new Nginx Docker container. I created a VM instance on Google Cloud and configured it for HTTP/HTTPS traffic. I replaced hard-coded IP addresses in the mobile and frontend code with our Google Cloud VM's IP address. Then, I built the project, uploaded it, and ran it. Before the demo presentation, I tested whether our deployed application was working from both mobile and web frontends.

## 2.3 ARINÇ DEMİR
I worked on creating the use-case diagram with Ramazan and Süleyman [#104](https://github.com/bounswe/bounswe2024group5/issues/104). Then, I created the sequence diagram for "Seeing Search History" [#120](https://github.com/bounswe/bounswe2024group5/issues/120). In addition to those tasks, I worked on the mobile app with Ramazan and Ebrar. First I did research on JavaScript, React and React native. I learned how to use those tools in order to help my teammates. I attended 2/3 meetings that we held with the mobile team. I contributed to the project in implementing the create post page [#153](https://github.com/bounswe/bounswe2024group5/issues/153). In addition, I implemented the semantic search functionality of the mobile app [#154](https://github.com/bounswe/bounswe2024group5/issues/154). Before the demo session, I was the only one who was able to run a simulator in their computer, so I did a lot of testing with my teammates. I also did some minor bug fixing before us submitting the release [#158](https://github.com/bounswe/bounswe2024group5/issues/158). Other than that, I wrote 1.8 and 1.10 of the Milestone Report. I submitted the release and wrote the instructions for running the mobile app.

For me, the first challenging thing was getting used to the JavaScript syntax. I expected to learn it very fast since I had experience with many programming languages, but it has many weird functionalities. How I solved the issue was I asked the things that were bugging me to chatgpt and asked it to create examples. I think that it is a great tool nowadays to learn something. The other challenging thing was to understand how frontend and backend communicate. I had no idea how validation, authentication worked beforehand. However, it turns out that the frameworks that we are using make that task very convenient, so a few youtube videos and google searches helped me get it.

## 2.4 ÖZGÜR DENİZ DEMİR
For this milestone, I first worked on drawing [class diagrams](https://github.com/bounswe/bounswe2024group5/issues/106) with my fellow teammates [Güney](https://github.com/bounswe/bounswe2024group5/wiki/Güney-Yüksel) and [Semih](https://github.com/bounswe/bounswe2024group5/wiki/Semih-Yılmaz). After that, I created the sequence diagram for creating a post.([#131](https://github.com/bounswe/bounswe2024group5/issues/131)). But most of my efforts for this milestone were put into the implementation of the front-end part of our MVP. I initialized our front-end project and [redesigned](https://github.com/bounswe/bounswe2024group5/wiki/Mockups-for-the-project.) our login and registration pages. After that, I implemented those pages in React with my front-end teammates [Umut](https://github.com/bounswe/bounswe2024group5/wiki/Abdullah-Umut-Hamzaoğulları) and [Güney](https://github.com/bounswe/bounswe2024group5/wiki/Güney-Yüksel). ([#144](https://github.com/bounswe/bounswe2024group5/issues/144)). We held a [meeting](https://github.com/bounswe/bounswe2024group5/wiki/Frontend-Meeting-Notes-%231) as front-end team. I also dockerized([#145](https://github.com/bounswe/bounswe2024group5/issues/145)) our front-end project so that it could work seamlessly with the rest of our project and could be deployed easily.

## 2.5 ABDULLAH UMUT HAMZAOĞULLARI
For this milestone, I first worked on drawing [sequence diagram](https://github.com/bounswe/bounswe2024group5/issues/143) for refresh page. Mostly, my part was in the frontend team. I added crucial features to frontend. Some of them are: [Password hiding, redesigning routers for login and registration pages, putting a (non-functional) search bar in the feed page, creating a log out button, and providing general feedback to the general design](https://github.com/bounswe/bounswe2024group5/issues/144). My teammates were [Deniz](https://github.com/bounswe/bounswe2024group5/wiki/%C3%96zg%C3%BCr-Deniz-Demir) and [Güney](https://github.com/bounswe/bounswe2024group5/wiki/G%C3%BCney-Y%C3%BCksel). ([#144](https://github.com/bounswe/bounswe2024group5/issues/144)). I attended the [front end meeting](https://github.com/bounswe/bounswe2024group5/wiki/Frontend-Meeting-Notes-%231). I've also contributed to front-end parts of the Customer Milestone 2 Report.

## 2.6 ASUDE EBRAR KIZILOĞLU
For this milestone, I initially worked on the use-case diagram as a reviewer. After my teammates created the first draft, I did an [exhaustive review](https://github.com/bounswe/bounswe2024group5/issues/104#issuecomment-2043397538) and held a meeting with Suleyman. to further improve the diagram. Then, I took the initiative in my group to ask for feedback from the teaching staff for the class and use-case diagrams. Then, I determined which sequence diagrams we would design and assigned them to the team members, see [issue 111](https://github.com/bounswe/bounswe2024group5/issues/111). I worked on the sequence diagrams [Load Feed Page](https://github.com/bounswe/bounswe2024group5/wiki/Sequence-Diagrams#8-load-feed-page), [Like a Post](https://github.com/bounswe/bounswe2024group5/wiki/Sequence-Diagrams#9-like-a-post), and [Comment to a Post](https://github.com/bounswe/bounswe2024group5/wiki/Sequence-Diagrams#10-comment-to-a-post). I also initialized the first draft of this milestone report. I wrote the sections 1.1, 1.2, 1.5, 1.6, 1.7, and 1.9. I also contributed to 1.8 and 1.10 in terms of mobile implementation.

In terms of implementation, I was a part of the mobile team. Not having any prior mobile experience, I started by getting familiar with React Native, and TypeScript. With supportive guidance from my teammate Ramazan, I implemented the [personal profile page](https://github.com/bounswe/bounswe2024group5/blob/main/mobile/melodify/screens/ProfilePage.tsx), [#136](https://github.com/bounswe/bounswe2024group5/issues/136). Then, I worked on some design details to make personal and feed pages look similar to each other, and to the web design. I worked together with Ramazan to resolve the node version issue we encountered and took [notes](https://github.com/bounswe/bounswe2024group5/blob/main/mobile/environment.md) of the solution in our repo. I attended and took [notes](https://github.com/bounswe/bounswe2024group5/wiki/Mobile-Team-Meeting-Notes-(MVP)) during all the mobile team meetings. I worked with Ramazan on a connection with the back end, [#152](https://github.com/bounswe/bounswe2024group5/issues/152). I also worked on resolving minor bugs, [#158](https://github.com/bounswe/bounswe2024group5/issues/158) we encountered in mobile at the last minute, alongside my teammates. For the demo of our project, I organized the flow of our demo and presented it with Suleyman and Abdullah Umut. I actively took part in almost all group organizations (to the extent of my technical knowledge).

For me, the most challenging part was to comprehend the scope of the implementation, and how mobile front-end and back-end come together to deploy an application. I have not had any prior experience with such development and almost all of the technologies we have used were new to me. Although I initially struggled a bit, I did research and asked lots of questions to more experienced teammates to get familiar with the work and I tried my best to contribute to the mobile development of the application. Now that I have more insight into the scope of app development, I am eager to contribute more in the next chapter of our project.

## 2.7 SÜLEYMAN EMİR TAŞAN
In our journey, I collaborated closely with Arınç and Ramazan in crafting detailed [use-case diagrams](https://github.com/bounswe/bounswe2024group5/issues/104), laying the groundwork for our project. As a meticulous reviewer of our [Class diagrams](https://github.com/bounswe/bounswe2024group5/issues/106), I provided insightful feedback, enhancing their clarity and utility. Similarly, I meticulously did two [sequence diagrams](https://github.com/bounswe/bounswe2024group5/issues/111), also I was the reviewer of the remaining sequence diagrams. Transitioning to the challenging terrain of backend development, I immersed myself in [API design](https://github.com/bounswe/bounswe2024group5/issues/122), providing crucial feedback to elevate our backend architecture. Grappling with the intricacies of backend fundamentals, I swiftly acquired essential skills, bolstering our team's capabilities. Throughout our journey, I provided some feedbacks to Utku as I took on the role of a reviewer across multiple stages of back-end development. Engaging directly in endpoint testing, I ensured the robustness and reliability of our codebase. In a collaborative effort with Semih, I spearheaded the integration of the [Wikidata API](https://github.com/bounswe/bounswe2024group5/pull/155), enhancing our project's data capabilities. Additionally, I helped with Utku to streamline the Mobile team's processes through effective dockerization. Lastly, I took charge of preparing and delivering our team's demo presentation, representing the backend team with confidence and clarity, showcasing our collective achievements. I also took back-end meeting notes and wrote them into [wiki](https://github.com/bounswe/bounswe2024group5/issues/162). During the implementation process, I did [huge changes in RAM](https://github.com/bounswe/bounswe2024group5/issues/138).

The most challenging phase for me was the implementation phase. I learned a lot of new things and it was very difficult to put them into practice. I received help in many places and followed the lead of my friends. However, I can say that I have reached a stage where I can contribute sufficiently to my team in the following stages.
## 2.8 SEMİH YILMAZ
I collaborated with Güney and Deniz on the initial version of the [class diagram](https://github.com/bounswe/bounswe2024group5/wiki/Class-Diagram). Subsequently, I revised it based on feedback from the TA [#106](https://github.com/bounswe/bounswe2024group5/issues/106). Additionally, I developed a sequence diagram for modifying profile details [#128](https://github.com/bounswe/bounswe2024group5/issues/128) and reviewed several other sequence diagrams. I conducted research on best practices for RESTful API design [#109](https://github.com/bounswe/bounswe2024group5/issues/109) and collaborated with Utku on the API design [#122](https://github.com/bounswe/bounswe2024group5/issues/122). I organized API paths and familiarized myself with Swagger for documenting APIs. I structured a relational database that covers requirements and wrote MySQL create table queries for it [#132](https://github.com/bounswe/bounswe2024group5/issues/132) . As a beginner, I dedicated myself to learning backend development with the Java Spring Framework. Later, I integrated a wiki data API call feature into the backend and established corresponding APIs for our mobile and web applications with assistance from Süleyman [#155](https://github.com/bounswe/bounswe2024group5/pull/155). Finally, I reviewed backend meeting notes and added missing action items.
## 2.9 GÜNEY YÜKSEL
Wrote the majority of the first version of [Class Diagram](https://github.com/bounswe/bounswe2024group5/wiki/Class-Diagram) alongside two of my teammates. Learned React on a basic level. Wrote the small part of the frontend part, one of the routers, to be precise. Wrote the [Filter Posts](https://github.com/bounswe/bounswe2024group5/wiki/Sequence-Diagrams#13-filter-posts) and [Filter Events](https://github.com/bounswe/bounswe2024group5/wiki/Sequence-Diagrams#14-filter-events) parts of the sequence diagrams.

*** 

# Main Authors
[Ebrar](https://github.com/bounswe/bounswe2024group5/wiki/Asude-Ebrar-K%C4%B1z%C4%B1lo%C4%9Flu), [Utku](https://github.com/bounswe/bounswe2024group5/wiki/Halil-Utku-%C3%87elik), [Arınç](https://github.com/bounswe/bounswe2024group5/wiki/Ar%C4%B1n%C3%A7-Demir), [Abdullah Umut](https://github.com/bounswe/bounswe2024group5/wiki/Abdullah-Umut-Hamzao%C4%9Fullar%C4%B1), [Deniz](https://github.com/bounswe/bounswe2024group5/wiki/%C3%96zg%C3%BCr-Deniz-Demir).