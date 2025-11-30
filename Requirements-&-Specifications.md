# SWPP 2025 Project Team 10 - Requirements & Specifications

**Project**: Book Bartering Social Network  
**Team**: Team 10

---

## Document Revision History
| version | date                 | message                                  |
| ------- | -------------------- | -----------------------------------------|
| 1.0     | 2025-10-03           | initial                                  |
| 2.0     | 2025-10-19           | Iteration 2 update( features & UI refine)|
| 3.0     | 2025-11-16           | Iteration 4 update                       |
| 4.0     | 2025-11-30           | Iteration 5 update (AI barter + explore, onboarding + notifications) |

---
## Iteration 2 Changes (Snapshot)

- Connected **User Information Backend** – user profile and account data now fetched and updated through API.  
- Implemented **Book Review Posting** – users can create and submit reviews successfully.  
- Completed **Home Feed Frontend** – main feed UI shows book cards and updates correctly.

---

## Iteration 5 Changes (Snapshot)

- **Taste Onboarding wired** – seven-step genre/author/book survey persists to `UserTaste` and flags `has_initial_taste` for personalization.  
- **AI-assisted Barter** – barter creation auto-selects up to 3 of the requester’s available books (remote AI or fallback) and stores reasons/messages; recipient accepts one to swap ownership.  
- **Explore Recommendations** – `/explore/recommendations/` surfaces AI-ranked available books excluding the user’s own library.  
- **Notifications & Social hooks** – follow, post-like, comment, wishlist, and barter events emit in-app notifications; home feed supports like/comment.  
- **Library/Wishlist alignment** – book search, wishlist toggles, and reading status endpoints are live; profile shows favorite genres and trade locations.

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

This section details the project's core functionalities through user stories in the Connextra format, aligned with the current implementation.

**1. Completing Taste Onboarding**
* **As a** new user, **I want to** submit my favorite genres/authors/books during onboarding, **so that** recommendations and barter suggestions are relevant.
* **Acceptance Criteria:**
    * **Given** I finish the onboarding survey,
    * **When** I submit my selections,
    * **Then** the server saves them to my profile and marks `has_initial_taste` as true.

**2. Recording Reading History**
* **As an** avid reader, **I want to** log my reading status and notes per owned book, **so that** I can track progress and keep personal feedback.
* **Acceptance Criteria:**
    * **Given** I select a book in my library,
    * **When** I set status, pages read, or notes,
    * **Then** the change is stored and appears in my reading list.

**3. Requesting a Book Exchange**
* **As a** user who found a book I want, **I want to** send a barter request with candidate books the system suggests, **so that** the owner can pick the best swap.
* **Acceptance Criteria:**
    * **Given** I tap “Request Exchange” on another user’s book or post,
    * **When** I confirm the request,
    * **Then** up to 3 of my available books are proposed (AI first, random fallback) and the owner receives a notification.

**4. Approving and Completing an Exchange**
* **As a** recipient of a barter request, **I want to** review the proposed books and accept one, **so that** ownership swaps automatically and both sides are notified.
* **Acceptance Criteria:**
    * **Given** I open the barter approval screen,
    * **When** I accept one offered book,
    * **Then** both book statuses change to `traded`, non-selected offers are released, and notifications go to both users.

**5. Receiving Personalized Recommendations**
* **As a** user browsing for ideas, **I want to** see AI-curated books I don’t own, **so that** I can discover barterable titles nearby.
* **Acceptance Criteria:**
    * **Given** I open the Explore tab,
    * **When** recommendations load,
    * **Then** I see available books (excluding mine) ranked by taste/genre match with owner info and cover images.

---

## 5. Non-functional Requirements

### 5.1 Performance & Latency
* AI-powered recommendations and user match scores must be calculated and displayed within **3 seconds** (fallback to heuristic list if remote AI is unavailable).
* Infinite scrolling through book lists or user profiles must load additional content seamlessly with a maximum delay of **1 second**.
* Book cover images should utilize lazy loading, initially displaying a placeholder to reduce initial load times and improve perceived performance.

### 5.2 Usability & Accessibility
* The application must feature a simple and intuitive interface inspired by familiar, popular apps to reduce the learning curve for new users.
* The UI must be designed for ease of single-handed use on typical Android smartphones, with clear fonts and layouts to ensure high legibility.

### 5.3 Security
* All user data, especially personal information (profiles, reading history) and location data, must be securely stored and transmitted over encrypted channels (HTTPS) to protect user privacy.
* Social logins (Google/Kakao) must verify provider tokens server-side before issuing JWTs.

### 5.4 Reliability & Network Handling
* The application must handle unstable or slow network connections gracefully by providing clear visual feedback, such as loading indicators or shimmer effects, during data retrieval.
* Key data, such as a user's own bookshelf, should be cached to allow for limited functionality even in poor network conditions.

---

## 6. User Interface (UI) Requirements

The detailed UI/UX design, including wireframes, mockups, and user flow diagrams, is maintained on Figma. The image below provides a high-level overview of the key screens.

**Figma Link**: [TEAM10 UI/UX Design](https://www.figma.com/design/zVqssDnjTZyszQJbfSClTT/TEAM10?node-id=0-1&t=ctCP6O4qol6z5Qyg-1)

**UI Overview**:
![TEAM10 UI Overview](https://github.com/user-attachments/assets/d226b2fa-f156-4c53-89b3-c89b7c7dcc13)

---
**End of Document**
