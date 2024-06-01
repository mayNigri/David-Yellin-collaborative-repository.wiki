# Revised Class Design for Web Application

## Classes and Their Key Responsibilities

### 1. User
- **Attributes**:
  - userID: String
  - username: String
  - email: String
  - password: String
  - role: Enum (Admin, StandardUser)
  - favorites: List of LessonID (References to Lessons that the user has favorited)
- **Methods**:
  - login(email, password): Boolean
  - logout(): void
  - updateProfile(details): void
  - addFavorite(lessonID: String): void
  - removeFavorite(lessonID: String): void

### 2. Lesson
- **Attributes**:
  - lessonID: String
  - title: String
  - description: String
  - category: String
  - contentURL: String (URLs to videos or external resources)
  - uploaderID: String (Reference to User)
  - averageRating: Float (average of user ratings)
  - ratingsCount: Integer (number of ratings received)
- **Methods**:
  - upload(): void
  - update(details): void
  - delete(): void
  - addRating(userID: String, rating: Integer): void
  - calculateAverageRating(): void

### 3. Comment
- **Attributes**:
  - commentID: String
  - lessonID: String (Reference to Lesson)
  - authorID: String (Reference to User)
  - text: String
  - timestamp: DateTime
- **Methods**:
  - post(): void
  - edit(newText): void
  - delete(): void

## Relationships
- **User** to **Lesson**: One-to-Many (A user can upload multiple lessons)
- **Lesson** to **Comment**: One-to-Many (A lesson can have multiple comments)
- **User** to **Comment**: One-to-Many (A user can post multiple comments)
