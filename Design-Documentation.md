_This design documentation is a living document intended for the development team. It provides a clear implementation roadmap and will be updated as the project evolves._

## Document Revision History

| version | date              | message                |
| ------- | ----------------- | ---------------------- |
| 1.0     | October 2, 2025 | Initial draft created. |
|         |                   |                        |

## System Design

### System Architecture

We will adopt a **Client-Server Architecture** for "서로서로 도서관". This architecture clearly separates the user interface (client) from the core logic and data management (server), allowing for modular development and scalability. The system consists of four main components:

1.  **Client (Android Application):** The user-facing mobile application built for Android. It is responsible for rendering the user interface, handling user input, and communicating with the backend server via RESTful API calls.
2.  **Backend Server:** The central hub of our system. It exposes a set of APIs for the client to consume. Its responsibilities include user authentication, managing user profiles and book data, processing exchange transactions, and interacting with the AI Recommendation Engine.
3.  **Database:** A persistent storage system that holds all application data, such as user information, book details, reading histories, exchange listings, and community data. We will use a relational database (e.g., PostgreSQL) to ensure data integrity through well-defined schemas.
4.  **AI Recommendation Engine:** A specialized service responsible for generating personalized book and exchange partner recommendations. It processes user data (reading history, genres, ratings) to train its models and provides recommendation results to the Backend Server.

**External Libraries/Services:**
* **Client (Android):** Retrofit2 (for network communication), Glide (for image loading), Google Maps API (for location features).
* **Backend Server:** FastAPI/Django (web framework), JWT libraries (for authentication), SQLAlchemy (ORM for database interaction).
* **AI Engine:** TensorFlow/PyTorch, Scikit-learn.

**High-Level Architecture Diagram:**

_A high-level diagram illustrating the interaction between the Client, Backend Server, Database, and AI Recommendation Engine will be placed here. This diagram will show the flow of data and API calls between the components._

----------------

`[INSERT SYSTEM ARCHITECTURE DIAGRAM HERE]`

----------------

### Class Diagrams and Data Models

#### Class Diagram

The class diagram below illustrates the key entities of our system and their relationships. It serves as a blueprint for our object-oriented design and helps in understanding the static structure of the application. The main classes include `User`, `Book`, `ExchangeListing`, and `ExchangeTransaction`, which model the core concepts of our book-bartering platform.

----------------
_The class diagram image exported from the `.drawio` file will be embedded here._

`[INSERT CLASS DIAGRAM IMAGE HERE]`
-----------------

#### Data Model (Database Schema)

The following tables represent the schema for our relational database. This schema is derived from the class diagram and is designed to efficiently store and retrieve application data. Primary keys are denoted by `(PK)` and foreign keys by `(FK)`.

* **users**
    * `user_id` (PK, String)
    * `name` (String)
    * `email` (String, Unique)
    * `password_hash` (String)
    * `location` (String)
    * `preferences` (JSON/Text)
    * `created_at` (Timestamp)

* **books**
    * `book_id` (PK, String)
    * `owner_id` (FK, references users.user_id)
    * `title` (String)
    * `author` (String)
    * `isbn` (String)
    * `condition` (String)
    * `notes` (Text)
    * `created_at` (Timestamp)

* **exchange_listings**
    * `listing_id` (PK, String)
    * `book_id` (FK, references books.book_id)
    * `user_id` (FK, references users.user_id)
    * `status` (String: e.g., 'active', 'inactive', 'completed')
    * `posted_date` (Timestamp)
    * `description` (Text)

* **exchange_transactions**
    * `transaction_id` (PK, String)
    * `listing_id` (FK, references exchange_listings.listing_id)
    * `requester_id` (FK, references users.user_id)
    * `offered_book_id` (FK, references books.book_id)
    * `status` (String: e.g., 'pending', 'accepted', 'rejected', 'completed')
    * `created_at` (Timestamp)
    * `completed_at` (Timestamp)

## Testing Plan

_(Note: This section will be detailed starting from Iteration 3 as per the guidelines.)_

### Unit Testing & Integration Testing

* **Frameworks:** We plan to use JUnit? and Mockito? for backend unit testing, and Espresso? for Android UI and integration testing.
* **Coverage Goals:** Our goal is to achieve over 70% test coverage for our business logic in the backend (Models and Services). For the Android client, we will focus on testing critical user flows such as user login, book registration, and the exchange process.

### Acceptance Testing

The User Acceptance Test (UAT) will be conducted based on the key user stories defined in the Requirements & Specifications document. The following 5 user stories will be the primary focus for our acceptance tests:

1.  Recording Reading History
2.  Requesting a Book Exchange
3.  Receiving Personalized Recommendations
4.  Finding Nearby Exchange Partners
----------------------------
5.  Joining a Reading Circle
----------------------------