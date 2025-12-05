# SWPP 2025 Project Team 10 - Design Documentation

**Project**: Book Bartering Social Network  
**Team**: Team 10  

---

## Document Revision History
| version | date                 | message                |
| ------- | -------------------- | ---------------------- |
| 1.0     | 2025-10-03           | initial                |
| 2.0     | 2025-10-19  |Iteration 2 update (user info API, review posting, home feed UI) |
| 3.0     | 2025-11-2   |Iteration 3 update (testing and ci/cd pr check on github) |
| 4.0     | 2025-11-16  |Iteration 4 update (testing coverage)|
| 5.0     | 2025-11-30  |Iteration 5 update (AI-assisted barter & explore, onboarding wiring, notifications) |

---

## Table of Contents

1. [System Architecture](#1-system-architecture)
2. [Backend Class Diagrams](#2-backend-class-diagrams)
3. [Frontend Class Diagrams](#3-frontend-class-diagrams)
4. [Database ER Diagram](#4-database-er-diagram)
5. [Development Workflow](#5-development-workflow)
6. [API Architecture](#6-api-architecture)
7. [Testing Plan](#7-testing-plan)

---

### Iteration 5 Highlights
- Taste onboarding (7-step genre/author/book survey) persisted to `UserTaste` with `has_initial_taste` flag.
- AI-assisted barter creation proposes up to 3 tradeable books (remote API with fallback) and stores reasons/messages.
- Explore tab served by `/explore/recommendations/` to surface AI-ranked, available books the user does not own.
- Home feed supports create/like/comment plus wishlist/barter actions; notifications emitted for follows, likes, comments, wishlists, and barter events.
- Library endpoints cover book search, wishlist toggles, reading status, barter availability, and nearby owners.

---

## 1. System Architecture

### 1.1 High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Android App<br/>Kotlin + Jetpack Compose]
        B[Web Admin<br/>Django Admin]
    end
    
    subgraph "API Gateway Layer"
        C[Django REST Framework]
        D[Authentication<br/>JWT + OAuth2]
        E[CORS & Security]
    end
    
    subgraph "Application Layer"
        F[Accounts Service<br/>User Management]
        G[Books Service<br/>Catalog & Reviews]
        H[Social Service<br/>Posts & Interactions]
        I[Barter Service<br/>Exchange System]
        J[Notification Service<br/>Real-time Alerts]
    end
    
    subgraph "Data Layer"
        K[(PostgreSQL<br/>Primary Database)]
        L[Redis<br/>Cache & Sessions]
        M[AWS S3<br/>File Storage]
    end
    
    subgraph "External Services"
        N[Google OAuth]
        O[Facebook OAuth]
        P[Email Service<br/>AWS SES]
        Q[Push Notifications<br/>FCM]
    end
    
    A --> C
    B --> C
    
    C --> D
    C --> E
    
    D --> F
    C --> F
    C --> G
    C --> H
    C --> I
    C --> J
    
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    
    F --> L
    G --> L
    H --> L
    
    G --> M
    F --> M
    
    F --> N
    F --> O
    J --> P
    J --> Q
```

### 1.2 Technology Stack

**Backend**:
- Python 3.11 with Django 5.2.7 + Django REST Framework
- JWT auth via djoser/simplejwt, Google & Kakao social login, password reset, and onboarding taste flows
- SQLite for development; PostgreSQL targeted for staging/production
- AI integration module (local + optional remote FastAPI) powering barter and explore recommendations
- Celery/Redis available for async tasks and caching (optional in local dev)

**Frontend**:
- Kotlin 2.0, Android SDK 36 (min 26)
- Fragment + ViewBinding UI with Navigation Component; Hilt for DI; Retrofit + OkHttp networking; Glide/Coil for images
- Google Sign-In & Kakao SDK via Credential Manager
- Feature modules: auth, onboarding, home feed, library/wishlist, book detail, barter approval, explore, notifications

**DevOps**:
- GitHub Actions CI (lint/test) with coverage artifacts (`backend/htmlcov/`)
- Draft SSM-based deploy workflow for dev host; Docker support for container builds
- Pre-commit hooks (ruff/ktlint) and uv for Python dependency syncing

---

## 2. Backend Class Diagrams

### 2.1 Accounts Service

```mermaid
classDiagram
    class User {
        +UUID id
        +String email
        +String username
        +String first_name
        +String last_name
        +Text bio
        +String location
        +Date birth_date
        +ImageField profile_picture
        +String phone_number
        +Boolean is_profile_public
        +Boolean allow_direct_messages
        +Integer reputation_score
        +Integer successful_trades
        +DateTime created_at
        +DateTime updated_at
        +DateTime last_active
        +get_full_name() String
        +get_reputation_level() String
        +can_barter() Boolean
        +followers_count() Integer
        +following_count() Integer
        +books_count() Integer
    }
    
    class Follow {
        +UUID id
        +ForeignKey follower
        +ForeignKey following
        +DateTime created_at
        +is_mutual() Boolean
    }
    
    class UserSerializer {
        +Meta class
        +validate_email() String
        +validate_username() String
        +create() User
        +update() User
    }
    
    class UserViewSet {
        +queryset QuerySet
        +serializer_class Class
        +permission_classes List
        +list() Response
        +retrieve() Response
        +create() Response
        +update() Response
        +destroy() Response
        +follow() Response
        +unfollow() Response
        +followers() Response
        +following() Response
    }
    
    User "1" -- "*" Follow : follower
    User "1" -- "*" Follow : following
    UserSerializer ..> User : serializes
    UserViewSet ..> UserSerializer : uses
```

### 2.2 Books Service

```mermaid
classDiagram
    class Book {
        +UUID id
        +String title
        +String subtitle
        +Text description
        +String isbn_10
        +String isbn_13
        +Date publication_date
        +String edition
        +Integer pages
        +String language
        +ImageField cover_image
        +ForeignKey owner
        +String condition
        +String availability
        +Text owner_notes
        +Boolean is_for_barter
        +Decimal average_rating
        +Integer review_count
        +DateTime created_at
        +DateTime updated_at
        +author_names() String
        +is_available_for_barter() Boolean
    }
    
    class Author {
        +Integer id
        +String name
        +Text bio
        +Date birth_date
        +Date death_date
        +String nationality
        +DateTime created_at
    }
    
    class Publisher {
        +Integer id
        +String name
        +URLField website
        +Integer founded_year
        +String country
        +DateTime created_at
    }
    
    class Genre {
        +Integer id
        +String name
        +Text description
        +DateTime created_at
    }
    
    class BookReview {
        +Integer id
        +ForeignKey book
        +ForeignKey reviewer
        +Integer rating
        +String title
        +Text content
        +DateTime created_at
        +DateTime updated_at
        +helpful_count() Integer
    }
    
    class BookWishlist {
        +Integer id
        +ForeignKey user
        +ForeignKey book
        +Integer priority
        +Text notes
        +DateTime created_at
    }
    
    class BookCollection {
        +Integer id
        +String name
        +Text description
        +ForeignKey owner
        +Boolean is_public
        +DateTime created_at
        +DateTime updated_at
        +book_count() Integer
    }
    
    class ReadingStatus {
        +Integer id
        +ForeignKey user
        +ForeignKey book
        +String status
        +Integer pages_read
        +Date start_date
        +Date finish_date
        +Integer personal_rating
        +Text notes
        +DateTime created_at
        +DateTime updated_at
        +reading_progress() Float
    }
    
    Book "*" -- "*" Author
    Book "*" -- "1" Publisher
    Book "*" -- "*" Genre
    Book "1" -- "*" BookReview
    Book "1" -- "*" BookWishlist
    BookCollection "*" -- "*" Book
    ReadingStatus "*" -- "1" Book
```

### 2.3 Social Service

```mermaid
classDiagram
    class Post {
        +UUID id
        +ForeignKey author
        +String post_type
        +Text content
        +ForeignKey related_book
        +ImageField image
        +Boolean is_public
        +DateTime created_at
        +DateTime updated_at
        +like_count() Integer
        +comment_count() Integer
    }

    class PostLike {
        +Integer id
        +ForeignKey post
        +ForeignKey user
        +DateTime created_at
    }

    class Comment {
        +UUID id
        +ForeignKey post
        +ForeignKey author
        +Text content
        +ForeignKey parent_comment
        +DateTime created_at
        +DateTime updated_at
        +like_count() Integer
        +is_reply() Boolean
    }

    class CommentLike {
        +Integer id
        +ForeignKey comment
        +ForeignKey user
        +DateTime created_at
    }

    class BookClub {
        +UUID id
        +String name
        +Text description
        +ForeignKey creator
        +Boolean is_public
        +Integer max_members
        +ForeignKey current_book
        +ImageField club_image
        +DateTime created_at
        +DateTime updated_at
        +member_count() Integer
        +is_full() Boolean
    }

    class BookClubMembership {
        +Integer id
        +ForeignKey club
        +ForeignKey user
        +String role
        +DateTime joined_at
        +Boolean is_active
    }

    class BookClubDiscussion {
        +UUID id
        +ForeignKey club
        +String title
        +Text content
        +ForeignKey author
        +ForeignKey related_book
        +Boolean is_pinned
        +Boolean is_locked
        +DateTime created_at
        +DateTime updated_at
    }

    class DirectMessage {
        +UUID id
        +ForeignKey sender
        +ForeignKey recipient
        +Text content
        +Boolean is_read
        +DateTime read_at
        +ForeignKey related_book
        +ForeignKey related_barter_request
        +DateTime created_at
    }

    class UserActivity {
        +Integer id
        +ForeignKey user
        +String activity_type
        +String description
        +ForeignKey related_book
        +ForeignKey related_user
        +ForeignKey related_post
        +Boolean is_public
        +DateTime created_at
    }

    class Recommendation {
        +UUID id
        +ForeignKey recommender
        +ForeignKey recipient
        +ForeignKey book
        +Text message
        +Boolean is_read
        +Boolean is_accepted
        +Text response_message
        +DateTime created_at
        +DateTime responded_at
    }

    Post "1" -- "*" Comment
    Post "1" -- "*" PostLike
    Comment "1" -- "*" CommentLike
    Comment "1" -- "*" Comment : replies
    BookClub "1" -- "*" BookClubMembership
    BookClub "1" -- "*" BookClubDiscussion
```

### 2.4 Barter Service

```mermaid
classDiagram
    class BarterRequest {
        +UUID id
        +ForeignKey requester
        +ForeignKey recipient
        +ManyToMany offered_books
        +ManyToMany requested_books
        +Text message
        +String status
        +String preferred_meeting_type
        +String proposed_meeting_location
        +DateTime proposed_meeting_time
        +Text response_message
        +DateTime response_date
        +DateTime completed_date
        +Text completion_notes
        +DateTime created_at
        +DateTime updated_at
        +DateTime expires_at
        +is_active() Boolean
        +offered_books_count() Integer
        +requested_books_count() Integer
    }

    class BarterCounter {
        +Integer id
        +ForeignKey original_request
        +ForeignKey counter_by
        +ManyToMany offered_books
        +ManyToMany requested_books
        +Text message
        +String preferred_meeting_type
        +String proposed_meeting_location
        +DateTime proposed_meeting_time
        +Boolean is_accepted
        +DateTime created_at
    }

    class BarterTransaction {
        +Integer id
        +OneToOne barter_request
        +String status
        +String actual_meeting_location
        +DateTime actual_meeting_time
        +String meeting_type
        +DateTime completed_date
        +Boolean completion_confirmed_by_requester
        +Boolean completion_confirmed_by_recipient
        +Text transaction_notes
        +DateTime created_at
        +DateTime updated_at
        +is_completed() Boolean
    }

    class BarterRating {
        +Integer id
        +ForeignKey transaction
        +ForeignKey rater
        +ForeignKey rated_user
        +Integer rating
        +Integer communication_rating
        +Integer punctuality_rating
        +Integer book_condition_rating
        +Text feedback
        +Boolean would_barter_again
        +DateTime created_at
    }

    BarterRequest "1" -- "*" BarterCounter
    BarterRequest "1" -- "0..1" BarterTransaction
    BarterTransaction "1" -- "*" BarterRating
```

### 2.5 Notification Service

```mermaid
classDiagram
    class Notification {
        +UUID id
        +ForeignKey recipient
        +ForeignKey sender
        +String notification_type
        +String title
        +Text message
        +String priority
        +ForeignKey content_type
        +String object_id
        +Boolean is_read
        +DateTime read_at
        +Boolean is_email_sent
        +Boolean is_push_sent
        +DateTime created_at
        +DateTime expires_at
        +mark_as_read() void
    }

    class NotificationPreference {
        +Integer id
        +OneToOne user
        +Boolean email_barter_requests
        +Boolean email_barter_updates
        +Boolean email_messages
        +Boolean email_social_activity
        +Boolean push_barter_requests
        +Boolean push_barter_updates
        +Boolean push_messages
        +Boolean push_social_activity
        +String digest_frequency
        +Boolean quiet_hours_enabled
        +Time quiet_hours_start
        +Time quiet_hours_end
        +DateTime created_at
        +DateTime updated_at
    }

    class NotificationTemplate {
        +Integer id
        +String notification_type
        +String title_template
        +Text message_template
        +String email_subject_template
        +Text email_body_template
        +Boolean is_active
        +String default_priority
        +DateTime created_at
        +DateTime updated_at
    }

    class NotificationBatch {
        +UUID id
        +String title
        +Text message
        +Boolean target_all_users
        +ManyToMany target_users
        +Boolean is_sent
        +Integer sent_count
        +DateTime scheduled_at
        +DateTime sent_at
        +ForeignKey created_by
        +DateTime created_at
    }

    Notification "*" -- "1" NotificationPreference : user preferences
    NotificationTemplate "1" -- "*" Notification : template
```

---

## 3. Frontend Class Diagrams

### 3.1 MVVM Architecture Pattern

The frontend follows the Model-View-ViewModel (MVVM) architectural pattern with the following layers:

- **Model**: Data classes and repository layer
- **View**: Activities and Fragments with ViewBinding (Compose optional for future screens)
- **ViewModel**: Business logic and state management

### 3.2 User Authentication Module

```mermaid
classDiagram
    class LoginActivity {
        -LoginViewModel viewModel
        -ActivityLoginBinding binding
        +onCreate() void
        +observeLoginState() void
        +handleLoginSuccess() void
        +handleLoginError() void
        +navigateToHome() void
    }

    class LoginViewModel {
        -UserRepository repository
        -MutableLiveData~LoginState~ loginState
        -MutableLiveData~Boolean~ isLoading
        +login(email: String, password: String) void
        +loginWithGoogle() void
        +loginWithFacebook() void
        -validateCredentials() Boolean
        -handleLoginResponse() void
    }

    class UserRepository {
        -ApiService apiService
        -UserDao userDao
        -TokenManager tokenManager
        +login(email: String, password: String) Result~User~
        +socialLogin(token: String, provider: String) Result~User~
        +logout() Result~Unit~
        +getCurrentUser() User?
        +saveUser(user: User) void
        +refreshToken() Result~String~
    }

    class User {
        +String id
        +String email
        +String username
        +String firstName
        +String lastName
        +String profilePicture
        +Int reputationScore
        +Boolean isProfilePublic
        +toEntity() UserEntity
    }

    class ApiService {
        <<interface>>
        +login(request: LoginRequest) Response~LoginResponse~
        +socialLogin(request: SocialLoginRequest) Response~LoginResponse~
        +getProfile() Response~User~
        +updateProfile(user: User) Response~User~
        +refreshToken(token: String) Response~TokenResponse~
    }

    class UserDao {
        <<interface>>
        +insert(user: UserEntity) void
        +getUser(id: String) UserEntity?
        +deleteAll() void
        +update(user: UserEntity) void
    }

    LoginActivity --> LoginViewModel
    LoginViewModel --> UserRepository
    UserRepository --> ApiService
    UserRepository --> UserDao
    UserRepository --> User
```

### 3.3 Book Browsing Module

```mermaid
classDiagram
    class BookListFragment {
        -BookListViewModel viewModel
        -FragmentBookListBinding binding
        -BookAdapter adapter
        +onCreateView() View
        +observeBooks() void
        +onBookClick(book: Book) void
        +onSearchQuery(query: String) void
        +setupRecyclerView() void
    }

    class BookListViewModel {
        -BookRepository repository
        -MutableLiveData~List~Book~~ books
        -MutableLiveData~Boolean~ isLoading
        -MutableLiveData~String~ error
        +loadBooks() void
        +searchBooks(query: String) void
        +filterByGenre(genre: String) void
        +sortBy(criteria: SortCriteria) void
        +refreshBooks() void
    }

    class BookRepository {
        -ApiService apiService
        -BookDao bookDao
        +getBooks() Result~List~Book~~
        +searchBooks(query: String) Result~List~Book~~
        +getBookDetails(id: String) Result~Book~
        +addBook(book: Book) Result~Book~
        +updateBook(book: Book) Result~Book~
        +deleteBook(id: String) Result~Unit~
        +syncBooks() Result~Unit~
    }

    class Book {
        +String id
        +String title
        +String description
        +String isbn
        +String coverImage
        +List~Author~ authors
        +Publisher publisher
        +List~Genre~ genres
        +String condition
        +String availability
        +Boolean isForBarter
        +toEntity() BookEntity
    }

    class BookAdapter {
        -List~Book~ books
        -OnBookClickListener listener
        +onCreateViewHolder() ViewHolder
        +onBindViewHolder(holder: ViewHolder, position: Int) void
        +getItemCount() Int
        +updateBooks(books: List~Book~) void
    }

    BookListFragment --> BookListViewModel
    BookListViewModel --> BookRepository
    BookRepository --> ApiService
    BookRepository --> BookDao
    BookRepository --> Book
    BookListFragment --> BookAdapter
    BookAdapter --> Book
```

### 3.4 Barter Request Module

```mermaid
classDiagram
    class BarterRequestActivity {
        -BarterRequestViewModel viewModel
        -ActivityBarterRequestBinding binding
        +onCreate() void
        +observeBarterState() void
        +handleRequestSuccess() void
        +handleRequestError() void
        +selectBooks() void
    }

    class BarterRequestViewModel {
        -BarterRepository repository
        -MutableLiveData~BarterState~ barterState
        -MutableLiveData~List~Book~~ offeredBooks
        -MutableLiveData~List~Book~~ requestedBooks
        +createBarterRequest(request: BarterRequest) void
        +addOfferedBook(book: Book) void
        +addRequestedBook(book: Book) void
        +removeOfferedBook(book: Book) void
        +removeRequestedBook(book: Book) void
        +validateRequest() Boolean
    }

    class BarterRepository {
        -ApiService apiService
        -BarterDao barterDao
        +createRequest(request: BarterRequest) Result~BarterRequest~
        +getRequests() Result~List~BarterRequest~~
        +acceptRequest(id: String) Result~BarterRequest~
        +rejectRequest(id: String) Result~BarterRequest~
        +counterOffer(id: String, counter: BarterCounter) Result~BarterCounter~
        +getTransactions() Result~List~BarterTransaction~~
    }

    class BarterRequest {
        +String id
        +User requester
        +User recipient
        +List~Book~ offeredBooks
        +List~Book~ requestedBooks
        +String message
        +String status
        +String meetingType
        +String meetingLocation
        +DateTime meetingTime
        +toEntity() BarterRequestEntity
    }

    BarterRequestActivity --> BarterRequestViewModel
    BarterRequestViewModel --> BarterRepository
    BarterRepository --> ApiService
    BarterRepository --> BarterDao
    BarterRepository --> BarterRequest
```

### 3.5 Social Feed Module

```mermaid
classDiagram
    class FeedFragment {
        -FeedViewModel viewModel
        -FragmentFeedBinding binding
        -PostAdapter adapter
        +onCreateView() View
        +observePosts() void
        +onPostClick(post: Post) void
        +onLikeClick(post: Post) void
        +onCommentClick(post: Post) void
        +refreshFeed() void
    }

    class FeedViewModel {
        -SocialRepository repository
        -MutableLiveData~List~Post~~ posts
        -MutableLiveData~Boolean~ isLoading
        +loadFeed() void
        +refreshFeed() void
        +likePost(postId: String) void
        +unlikePost(postId: String) void
        +createPost(post: Post) void
        +deletePost(postId: String) void
    }

    class SocialRepository {
        -ApiService apiService
        -PostDao postDao
        +getFeed() Result~List~Post~~
        +createPost(post: Post) Result~Post~
        +likePost(postId: String) Result~Unit~
        +unlikePost(postId: String) Result~Unit~
        +getComments(postId: String) Result~List~Comment~~
        +addComment(postId: String, comment: Comment) Result~Comment~
    }

    class Post {
        +String id
        +User author
        +String postType
        +String content
        +Book? relatedBook
        +String? imageUrl
        +Int likesCount
        +Int commentsCount
        +Boolean isLiked
        +DateTime createdAt
        +toEntity() PostEntity
    }

    FeedFragment --> FeedViewModel
    FeedViewModel --> SocialRepository
    SocialRepository --> ApiService
    SocialRepository --> PostDao
    SocialRepository --> Post
```

---

## 4. Database ER Diagram

### 4.1 Complete Entity Relationship Diagram

_Implementation note_: the backend stores shared metadata in `BookPublication` and user-owned copies in `BookCopy`; the diagram below keeps a simplified `Book` entity for readability.

```mermaid
erDiagram
    User {
        uuid id PK
        string email UK
        string username
        string first_name
        string last_name
        text bio
        string location
        date birth_date
        string profile_picture
        string phone_number
        boolean is_profile_public
        boolean allow_direct_messages
        int reputation_score
        int successful_trades
        datetime created_at
        datetime updated_at
        datetime last_active
    }

    Follow {
        int id PK
        uuid follower_id FK
        uuid following_id FK
        datetime created_at
    }

    Book {
        uuid id PK
        string title
        string subtitle
        text description
        string isbn_10 UK
        string isbn_13 UK
        date publication_date
        string edition
        int pages
        string language
        string cover_image
        uuid owner_id FK
        string condition
        string availability
        text owner_notes
        boolean is_for_barter
        decimal average_rating
        int review_count
        datetime created_at
        datetime updated_at
    }

    Author {
        int id PK
        string name
        text bio
        date birth_date
        date death_date
        string nationality
        datetime created_at
    }

    Publisher {
        int id PK
        string name UK
        string website
        int founded_year
        string country
        datetime created_at
    }

    Genre {
        int id PK
        string name UK
        text description
        datetime created_at
    }

    BookReview {
        int id PK
        uuid book_id FK
        uuid reviewer_id FK
        int rating
        string title
        text content
        datetime created_at
        datetime updated_at
    }

    Post {
        uuid id PK
        uuid author_id FK
        string post_type
        text content
        uuid related_book_id FK
        string image
        boolean is_public
        datetime created_at
        datetime updated_at
    }

    Comment {
        uuid id PK
        uuid post_id FK
        uuid author_id FK
        text content
        uuid parent_comment_id FK
        datetime created_at
        datetime updated_at
    }

    PostLike {
        int id PK
        uuid post_id FK
        uuid user_id FK
        datetime created_at
    }

    BookClub {
        uuid id PK
        string name
        text description
        uuid creator_id FK
        boolean is_public
        int max_members
        uuid current_book_id FK
        string club_image
        datetime created_at
        datetime updated_at
    }

    BookClubMembership {
        int id PK
        uuid club_id FK
        uuid user_id FK
        string role
        datetime joined_at
        boolean is_active
    }

    DirectMessage {
        uuid id PK
        uuid sender_id FK
        uuid recipient_id FK
        text content
        boolean is_read
        datetime read_at
        uuid related_book_id FK
        uuid related_barter_request_id FK
        datetime created_at
    }

    BarterRequest {
        uuid id PK
        uuid requester_id FK
        uuid recipient_id FK
        text message
        string status
        string preferred_meeting_type
        string proposed_meeting_location
        datetime proposed_meeting_time
        text response_message
        datetime response_date
        datetime completed_date
        text completion_notes
        datetime created_at
        datetime updated_at
        datetime expires_at
    }

    BarterTransaction {
        int id PK
        uuid barter_request_id FK
        string status
        string actual_meeting_location
        datetime actual_meeting_time
        string meeting_type
        datetime completed_date
        boolean completion_confirmed_by_requester
        boolean completion_confirmed_by_recipient
        text transaction_notes
        datetime created_at
        datetime updated_at
    }

    BarterRating {
        int id PK
        int transaction_id FK
        uuid rater_id FK
        uuid rated_user_id FK
        int rating
        int communication_rating
        int punctuality_rating
        int book_condition_rating
        text feedback
        boolean would_barter_again
        datetime created_at
    }

    Notification {
        uuid id PK
        uuid recipient_id FK
        uuid sender_id FK
        string notification_type
        string title
        text message
        string priority
        boolean is_read
        datetime read_at
        boolean is_email_sent
        boolean is_push_sent
        datetime created_at
        datetime expires_at
    }

    User ||--o{ Follow : "follower"
    User ||--o{ Follow : "following"
    User ||--o{ Book : "owns"
    User ||--o{ BookReview : "writes"
    User ||--o{ Post : "creates"
    User ||--o{ Comment : "writes"
    User ||--o{ PostLike : "likes"
    User ||--o{ BookClub : "creates"
    User ||--o{ BookClubMembership : "joins"
    User ||--o{ DirectMessage : "sends"
    User ||--o{ DirectMessage : "receives"
    User ||--o{ BarterRequest : "requests"
    User ||--o{ BarterRequest : "receives"
    User ||--o{ BarterRating : "rates"
    User ||--o{ BarterRating : "rated"
    User ||--o{ Notification : "receives"

    Book }o--|| User : "owned_by"
    Book }o--o{ Author : "written_by"
    Book }o--o| Publisher : "published_by"
    Book }o--o{ Genre : "categorized_as"
    Book ||--o{ BookReview : "reviewed"
    Book ||--o{ Post : "related_to"

    Post ||--o{ Comment : "has"
    Post ||--o{ PostLike : "receives"
    Comment ||--o{ Comment : "replies_to"

    BookClub ||--o{ BookClubMembership : "has"

    BarterRequest ||--o| BarterTransaction : "becomes"
    BarterTransaction ||--o{ BarterRating : "rated"
```

---

## 5. Development Workflow

### 5.1 Git Workflow and Branching Strategy

```mermaid
gitGraph
    commit id: "Initial commit"
    branch dev
    checkout dev
    commit id: "Setup dev environment"

    branch feature/backend/accounts
    checkout feature/backend/accounts
    commit id: "Add User model"
    commit id: "Add authentication"
    commit id: "Add user tests"

    checkout dev
    merge feature/backend/accounts

    branch feature/frontend/login
    checkout feature/frontend/login
    commit id: "Add login UI"
    commit id: "Add login logic"

    checkout dev
    merge feature/frontend/login

    branch feature/backend/books
    checkout feature/backend/books
    commit id: "Add Book model"
    commit id: "Add book API"

    checkout dev
    merge feature/backend/books

    checkout main
    merge dev tag: "v1.0.0"
```

### 5.2 Branch Strategy

| Branch Type | Naming Convention | Purpose | Base Branch | Merge To |
|------------|-------------------|---------|-------------|----------|
| **main** | `main` | Production-ready code | - | - |
| **dev** | `dev` | Integration/staging | `main` | `main` |
| **feature** | `feature/<area>/<name>` | New features | `dev` | `dev` |
| **bugfix** | `bugfix/<issue-number>-<description>` | Bug fixes | `dev` | `dev` |
| **hotfix** | `hotfix/<issue-number>-<description>` | Urgent production fixes | `main` | `main` & `dev` |

**Examples**:
- `feature/backend/user-authentication`
- `feature/frontend/book-list-ui`
- `bugfix/123-fix-login-error`
- `hotfix/456-critical-security-patch`

### 5.3 Commit Message Convention

We follow the Conventional Commits specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:
```
feat(accounts): add user registration endpoint

Implement user registration with email validation
and password hashing using bcrypt.

Closes #123
```

```
fix(books): resolve ISBN validation error

Fixed the ISBN-13 validation regex to properly
handle hyphens and spaces.

Fixes #456
```

### 5.4 Pull Request Workflow

```mermaid
flowchart TD
    A[Create Feature Branch] --> B[Develop Feature]
    B --> C[Write Tests]
    C --> D[Run Local Tests]
    D --> E{Tests Pass?}
    E -->|No| B
    E -->|Yes| F[Commit Changes]
    F --> G[Push to Remote]
    G --> H[Create Pull Request]
    H --> I[CI/CD Checks]
    I --> J{Checks Pass?}
    J -->|No| K[Fix Issues]
    K --> F
    J -->|Yes| L[Code Review]
    L --> M{Approved?}
    M -->|Changes Requested| N[Address Feedback]
    N --> F
    M -->|Approved| O[Merge to Dev]
    O --> P[Delete Feature Branch]
```

### 5.5 CI/CD Pipeline

```mermaid
flowchart LR
    A[Push Code] --> B[Lint Check]
    B --> C[Security Scan]
    C --> D[Unit Tests]
    D --> E[Integration Tests]
    E --> F[Build]
    F --> G{Branch?}
    G -->|dev| H[Deploy to Staging]
    G -->|main| I[Deploy to Production]
    H --> J[Smoke Tests]
    I --> K[Health Check]
    J --> L[Notify Team]
    K --> L
```

**CI/CD Stages**:

1. **Code Quality Checks**
   - Python: Black, isort, flake8, mypy
   - Kotlin: ktlint, detekt
   - Line length: 79 characters (Python)

2. **Security Scanning**
   - Dependency vulnerability scanning
   - Secret detection
   - SAST (Static Application Security Testing)

3. **Testing**
   - Unit tests (70% of test suite)
   - Integration tests (20% of test suite)
   - E2E tests (10% of test suite)
   - Minimum coverage: 80%

4. **Build & Deploy**
   - Docker image build
   - Container registry push
   - Automated deployment to staging
   - Manual approval for production

### 5.6 Development Environment Setup

**Backend Setup**:
```bash
# Navigate to backend directory
cd backend

# Create virtual environment using .venv
python -m venv .venv

# Activate virtual environment
source .venv/bin/activate  # On macOS/Linux
.venv\Scripts\activate     # On Windows

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Run development server
python manage.py runserver
```

**Frontend Setup**:
```bash
# Navigate to frontend directory
cd frontend

# Build the project
./gradlew build

# Run tests
./gradlew test

# Run on emulator
./gradlew installDebug
```

---

## 6. API Architecture

### 6.1 API Endpoint Structure

```
Base path (no global prefix)
├── auth/
│   ├── login/, signup/, token/refresh/
│   ├── login/google|kakao/, signup/google|kakao/
│   ├── forgot/start|verify|reset/
│   ├── taste/ (GET/POST stepwise), onboarding/submit/
│   ├── profile/, profile/update/, preferences/
│   └── social/ (generic provider hook)
├── accounts/profile/me/ (GET, PUT, PATCH)
├── users/follow/{userId}/ (POST/DELETE)
├── library/
│   ├── reviews/ (+ {userId}/, {id}/like/)
│   ├── books/ (+ {uuid}/)
│   ├── books/search/?q=, books/{uuid}/wishlist/, books/{uuid}/toggle-barter/, books/{uuid}/nearby-owners/
│   ├── wishlist/ (+ {userId}/)
│   ├── collections/ (+ {id}/)
│   └── reading-status/ (+ {id}/)
├── home/ (feed)
├── posts/create/, posts/{id}/like|comments|barter|wishlist/
├── barter/requests/create/, requests/{id}/, requests/{id}/accept/{bookId}/, requests/{id}/reject/
├── explore/recommendations/, ai/barter-context/
├── notifications/ (+ {id}/read/)
└── api/schema|docs|redoc (OpenAPI)
```

### 6.2 Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Auth
    participant DB

    Client->>API: POST /auth/login
    API->>Auth: Validate credentials
    Auth->>DB: Query user
    DB-->>Auth: User data
    Auth->>Auth: Generate JWT tokens
    Auth-->>API: Access + Refresh tokens
    API-->>Client: 200 OK + tokens

    Note over Client: Store tokens securely

    Client->>API: GET /api/v1/books/
    Note over Client: Include: Authorization: Bearer {access_token}
    API->>Auth: Validate token
    Auth-->>API: Token valid
    API->>DB: Query books
    DB-->>API: Books data
    API-->>Client: 200 OK + books

    Note over Client: Access token expires

    Client->>API: POST /auth/refresh
    Note over Client: Include refresh token
    API->>Auth: Validate refresh token
    Auth->>Auth: Generate new access token
    Auth-->>API: New access token
    API-->>Client: 200 OK + new token
```

**Endpoints used**: `auth/login/`, `auth/signup/`, `auth/token/refresh/`, `auth/login|signup/google|kakao/`, `accounts/profile/me/`.

### 6.3 Barter Request Flow

```mermaid
sequenceDiagram
    participant Requester
    participant API
    participant Recipient
    participant DB
    participant Notify

    Requester->>API: POST /barter/requests/
    Note over Requester: Offer books + Request books
    API->>DB: Create BarterRequest
    DB-->>API: Request created
    API->>Notify: Send notification
    Notify-->>Recipient: Push notification
    API-->>Requester: 201 Created

    Recipient->>API: GET /barter/requests/{id}/
    API->>DB: Query request
    DB-->>API: Request details
    API-->>Recipient: 200 OK + details

    alt Accept Request
        Recipient->>API: POST /barter/requests/{id}/accept/
        API->>DB: Update status to 'accepted'
        API->>DB: Create BarterTransaction
        API->>Notify: Notify requester
        Notify-->>Requester: Acceptance notification
        API-->>Recipient: 200 OK
    else Reject Request
        Recipient->>API: POST /barter/requests/{id}/reject/
        API->>DB: Update status to 'rejected'
        API->>Notify: Notify requester
        Notify-->>Requester: Rejection notification
        API-->>Recipient: 200 OK
    else Counter Offer
        Recipient->>API: POST /barter/requests/{id}/counter/
        API->>DB: Create BarterCounter
        API->>Notify: Notify requester
        Notify-->>Requester: Counter offer notification
        API-->>Recipient: 201 Created
    end

    Note over Requester,Recipient: After successful exchange

    Requester->>API: POST /barter/ratings/
    Note over Requester: Rate recipient
    API->>DB: Create BarterRating
    API->>DB: Update user reputation
    API-->>Requester: 201 Created

    Recipient->>API: POST /barter/ratings/
    Note over Recipient: Rate requester
    API->>DB: Create BarterRating
    API->>DB: Update user reputation
    API-->>Recipient: 201 Created
```

**Implementation notes**
- `/barter/requests/create/` auto-picks up to 3 available books from the requester (AI recommendations first, random fallback) and stores `offered_book_ids` plus message snippets.
- Accepting via `/barter/requests/{id}/accept/{bookId}/` swaps ownership of the selected book and the requested book, marks both `traded`, and restores non-selected offers to `available`.
- Rejecting restores all book trade statuses; a legacy `/accept/` path sets status to `accepted` without ownership swap when needed for compatibility.

#### Explore Recommendations Flow
- Endpoint: `GET /explore/recommendations/?limit=10` (JWT required).
- AIRecommendationService builds context from the user’s taste profile, wishlist, and library; calls remote FastAPI if configured, otherwise ranks local `BookCopy` inventory.
- Recommendations exclude books owned by the requester and include owner info, cover image URL, and a score used for ordering.

### 6.4 API Response Format

**Success Response**:
```json
{
  "status": "success",
  "data": {
    "id": "uuid",
    "title": "Book Title",
    "author": "Author Name"
  },
  "message": "Operation completed successfully"
}
```

**Error Response**:
```json
{
  "status": "error",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {
      "field": "email",
      "issue": "Email format is invalid"
    }
  }
}
```

**Pagination Response**:
```json
{
  "status": "success",
  "data": {
    "results": [...],
    "count": 100,
    "next": "http://api.example.com/books/?page=2",
    "previous": null
  }
}
```

### 6.5 Testing Strategy

**Test Coverage Requirements**:

| Component | Unit Tests | Integration Tests | E2E Tests | Target Coverage |
|-----------|------------|-------------------|-----------|-----------------|
| Backend Models | ✓ | ✓ | - | 90%+ |
| Backend Views/APIs | ✓ | ✓ | ✓ | 85%+ |
| Backend Services | ✓ | ✓ | - | 90%+ |
| Frontend ViewModels | ✓ | - | - | 85%+ |
| Frontend Repositories | ✓ | ✓ | - | 80%+ |
| Frontend UI | - | - | ✓ | 70%+ |
| **Overall** | **70%** | **20%** | **10%** | **80%+** |

**Frontend Test Coverage**:

<img width="917" height="900" alt="frontend test coverage" src="https://github.com/user-attachments/assets/81168294-5f23-43be-a4f0-930c0904c826" />

**Backend Test Coverage**:

<img width="372" height="540" alt="backend test coverage" src="https://github.com/user-attachments/assets/7063d463-e307-4844-8fc6-5e9d27518a6d" />

**Test Execution**:

Backend:
```bash
# Run all tests
python manage.py test

# Run with coverage
coverage run --source='.' manage.py test
coverage report
coverage html

# Run specific app tests
python manage.py test accounts
python manage.py test books
```

Frontend:
```bash
# Run unit tests
./gradlew test

# Run instrumented tests
./gradlew connectedAndroidTest

# Generate coverage report
./gradlew jacocoTestReport
```

---

## 7. Testing Plan

_(Note: This section will be detailed starting from Iteration 3 as per the guidelines.)_

### 7.1 Unit Testing & Integration Testing

* **Frameworks:** Django test runner + pytest-style tests for backend; JUnit/MockK for Android unit tests; Espresso for instrumented UI tests.
* **Coverage Goals:** Target 80%+ on backend modules (auth, books, barter, social) and critical Android flows (auth, onboarding, library, barter approval). Coverage HTML is generated to `backend/htmlcov/`; Android Jacoco to `frontend/app/build/reports/jacoco/`.

### 7.2 Acceptance Testing

The User Acceptance Test (UAT) will be conducted based on the key user stories defined in the Requirements & Specifications document. The following 5 user stories will be the primary focus for our acceptance tests:

1. Completing Taste Onboarding
2. Recording Reading History
3. Requesting a Book Exchange (AI-proposed offers)
4. Approving and Completing an Exchange
5. Receiving Personalized Recommendations (Explore tab)


---

## Appendix

### A. Technology Versions

- **Backend**: Django 5.2.7, Python 3.11
- **Frontend**: Kotlin 2.0, Android SDK API 36 (min 26)
- **Database**: SQLite 3 (Development), PostgreSQL 14+ (Target for staging/prod)
- **Cache**: Redis 7+
- **Container**: Docker 24+

### B. External Dependencies

**Backend**:
- djangorestframework
- djangorestframework-simplejwt
- django-allauth
- djoser
- django-cors-headers
- drf-spectacular
- django-taggit, pillow
- celery
- channels
- boto3 (AWS S3)

**Frontend**:
- Retrofit + OkHttp
- Hilt
- Navigation Component + ViewBinding
- Glide/Coil (Image loading)
- Android Credential Manager, Google ID SDK, Kakao SDK

### C. Development Tools

- **Version Control**: Git, GitHub
- **CI/CD**: GitHub Actions
- **Code Quality**: Black, isort, flake8, mypy (Python), ktlint, detekt (Kotlin)
- **Testing**: pytest (Backend), JUnit (Frontend)
- **Documentation**: Markdown, Mermaid diagrams
- **Package Management**: uv (Python), Gradle (Kotlin)

---



classDiagram
    direction LR

    %% Classes
    class ClientView {
        +create_barter_request()
    }
    class AIRecommendationService {
        <<Facade>>
        +recommend_books_for_barter() List<Dict>
        -get_barter_context_data()
        -_call_remote_barter_recommendations()
    }
    class BarterRecommender {
        <<Subsystem>>
        +recommend() List<Recommendation>
    }
    class RemoteAIAPI {
        <<Subsystem>>
        +call_api()
    }

    %% Relationships
    ClientView --> AIRecommendationService : calls
    AIRecommendationService o-- BarterRecommender : uses (Local Strategy)
    AIRecommendationService o-- RemoteAIAPI : uses (Remote Strategy)

    note for AIRecommendationService "Responsibility:\n1. Manage all strategies (Strategy Pattern)\n2. Handle errors and fallback (Facade)"


classDiagram
    direction LR

    %% Interfaces and Abstract Classes
    class RecommendationStrategy {
        <<Interface>>
        +get_recommendations(Context) List<Dict>
    }

    %% Concrete Strategies
    class RemoteStrategy {
        +get_recommendations()
    }
    class LocalStrategy {
        +get_recommendations()
    }
    class FallbackStrategy {
        +get_recommendations()
    }

    %% Context
    class AIRecommendationService {
        <<Context / Facade>>
        -current_strategy: RecommendationStrategy
        +recommend_books_for_barter()
        +select_strategy(is_available)
    }

    %% Relationships
    RemoteStrategy --|> RecommendationStrategy
    LocalStrategy --|> RecommendationStrategy
    FallbackStrategy --|> RecommendationStrategy

    AIRecommendationService ..> RecommendationStrategy : selects/uses

    note for AIRecommendationService "The context selects one Concrete Strategy\nbased on availability (e.g., if Remote API fails)."

**End of Document**
