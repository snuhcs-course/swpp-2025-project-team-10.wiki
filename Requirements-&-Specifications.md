# SWPP 2025 Project Team 10 - Requirements & Specifications

**Project**: Book Bartering Social Network  
**Team**: Team 10

---

## Document Revision History
| version | date                 | message                                  |
| ------- | -------------------- | -----------------------------------------|
| 1.0     | 2025-10-03           | initial                                  |
| 2.0     | 2025-10-19           | Iteration 2 update( features & UI refine)|
|         |                      |                                          |

---
## Iteration 2 Changes (Snapshot)

- Connected **User Information Backend** – user profile and account data now fetched and updated through API.  
- Implemented **Book Review Posting** – users can create and submit reviews successfully.  
- Completed **Home Feed Frontend** – main feed UI shows book cards and updates correctly.

---

## Table of Contents

1. [Project Abstract](#1-project-abstract)
2. [Target Customer](#2-target-customer)
3. [Competitive Landscape](#3-competitive-landscape)
4. [Functional Requirements](#4-functional-requirements)
5. [Non-functional Requirements](#5-non-functional-requirements)
6. [User Interface (UI) Requirements](#6-user-interface-ui-requirements)

---

## 1. Project Abstract

**서로서로 도서관** is a mobile book-bartering platform designed to reconnect readers and revitalize the culture of sharing books. In an age where digital media often overshadows literature, many books are left forgotten on shelves. Our application addresses this by creating a community where users can not only exchange physical books but also share their reading insights and impressions. Moving beyond the price-focused model of typical second-hand marketplaces, our platform uses an AI-powered recommendation system to match users based on their reading history, preferences, and physical proximity. By facilitating meaningful exchanges and fostering local reading communities, our application aims to transform solitary books into shared experiences, helping novice readers discover new interests and avid readers find new homes for their beloved books.

---

## 2. Target Customer

Our target customers can be categorized into three main groups:

* **Avid Readers**: Individuals with extensive personal libraries who are open to sharing or exchanging books they have already read.
* **Novice Readers**: Those who are new to reading or feel uncertain about choosing their next book, seeking guidance and recommendations.
* **Community-Oriented Readers**: People who enjoy the social aspects of reading, such as discussing books and sharing impressions with others.

---

## 3. Competitive Landscape

Our primary competitors are traditional second-hand book marketplaces (e.g., Aladin Used Bookstore) and major e-book subscription services (e.g., Millie's Library). "Soro-Soro Library" differentiates itself by focusing on the exchange of **physical books** and fostering **hyper-local community interaction**, rather than monetary transactions or solitary digital reading. Our value lies in connecting readers through shared physical books and insights, facilitated by an intelligent matching system.

| Feature                          | Aladin Used Bookstore | Millie’s Library | 서로서로 도서관 |
| -------------------------------- | :-------------------: | :--------------: | :---------------: |
| Focus on Book Exchange (Bartering) |           X           |        X         |         O         |
| AI-Powered Personal Recommendation |           X           |        O         |         O         |
| Community Features (Reading Circles) |           X           |        X         |         O         |
| Sharing Reading Insights & Notes |           X           |        O         |         O         |
| Location-Based User Matching   |           X           |        X         |         O         |

---

## 4. Functional Requirements

### 4.1 User Stories

This section details the project's core functionalities through user stories in the Connextra format.

**1. Recording Reading History**
* **As an** avid reader, **I want to** easily record my reading history and personal notes, **so that** I can keep a digital log of my literary journey and showcase my collection to others.
* **Acceptance Criteria:**
    * **Given** I am on the "My Library" page,
    * **When** I press the "Add Book" button and search for a title,
    * **Then** the book is added to my virtual bookshelf with options to add personal notes or a review.

**2. Requesting a Book Exchange**
* **As a** community-oriented reader, **I want to** request a book exchange with a nearby user who has a book I want, **so that** I can acquire a new book while connecting with someone from my local community.
* **Acceptance Criteria:**
    * **Given** I have found a book I want on another user's shelf,
    * **When** I press the "Request Exchange" button and select a book from my own collection to offer,
    * **Then** the book owner receives a notification with my exchange request.

**3. Receiving Personalized Recommendations**
* **As a** novice reader, **I want to** receive personalized book recommendations based on my registered interests, **so that** I can easily discover new books that I am likely to enjoy.
* **Acceptance Criteria:**
    * **Given** I have completed the onboarding process by selecting my interests,
    * **When** I navigate to the home screen,
    * **Then** I see a "Recommended for You" section populated with book suggestions tailored to my profile.

**4. Finding Nearby Exchange Partners**
* **As a** user looking for a convenient exchange, **I want to** see potential exchange partners ranked by their proximity to me, **so that** I can arrange an easy and quick in-person book swap.
* **Acceptance Criteria:**
    * **Given** I am viewing the list of users who own a specific book,
    * **When** I enable location-based sorting,
    * **Then** the list is re-ordered to show the closest users first.

**5. Discovering Books Through Others' Reviews**
* **As a** reader, **I want to** browse other users' book reviews and notes, **so that** I can discover new perspectives and get inspiration for my next read.
* **Acceptance Criteria:**
    * **Given** I am viewing the details of a specific book,
    * **When** I scroll down to the "Reviews from other readers" section,
    * **Then** I can see a list of reviews for that book, including user ratings and their written notes.

---

## 5. Non-functional Requirements

### 5.1 Performance & Latency
* AI-powered recommendations and user match scores must be calculated and displayed within **3 seconds**.
* Infinite scrolling through book lists or user profiles must load additional content seamlessly with a maximum delay of **1 second**.
* Book cover images should utilize lazy loading, initially displaying a placeholder to reduce initial load times and improve perceived performance.

### 5.2 Usability & Accessibility
* The application must feature a simple and intuitive interface inspired by familiar, popular apps to reduce the learning curve for new users.
* The UI must be designed for ease of single-handed use on typical Android smartphones, with clear fonts and layouts to ensure high legibility.

### 5.3 Security
* All user data, especially personal information (profiles, reading history) and location data, must be securely stored and transmitted over encrypted channels (HTTPS) to protect user privacy.

### 5.4 Reliability & Network Handling
* The application must handle unstable or slow network connections gracefully by providing clear visual feedback, such as loading indicators or shimmer effects, during data retrieval.
* Key data, such as a user's own bookshelf, should be cached to allow for limited functionality even in poor network conditions.

---

## 6. User Interface (UI) Requirements

The detailed UI/UX design, including wireframes, mockups, and user flow diagrams, is maintained on Figma. The image below provides a high-level overview of the key screens.

**Figma Link**: [TEAM10 UI/UX Design](https://www.figma.com/design/zVqssDnjTZyszQJbfSClTT/TEAM10?node-id=0-1&t=ctCP6O4qol6z5Qyg-1)

**UI Overview**:
![TEAM10 UI Overview](https://github.com/user-attachments/assets/33323541-a435-4fe3-b0ac-3e9084dc6761)

---
**End of Document**