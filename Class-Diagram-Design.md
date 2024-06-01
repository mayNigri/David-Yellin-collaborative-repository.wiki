# Class Design for Web Application

## Classes and Their Key Responsibilities

### 1. User
- **Attributes**:
  - userID: String
  - username: String
  - email: String
  - password: String
  - role: Enum (Admin, StandardUser)
- **Methods**:
  - login(email, password): Boolean
  - logout(): void
  - updateProfile(details): void

### 2. Lesson
- **Attributes**:
  - lessonID: String
  - title: String
  - description: String
  - category: String
  - contentURL: String (URLs to videos or external resources)
  - uploaderID: String (Reference to User)
- **Methods**:
  - upload(): void
  - update(details): void
  - delete(): void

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

### 4. Favorite
- **Attributes**:
  - userID: String (Reference to User)
  - lessonID: String (Reference to Lesson)
- **Methods**:
  - add(): void
  - remove(): void

### 5. Rating
- **Attributes**:
  - ratingID: String
  - lessonID: String (Reference to Lesson)
  - userID: String (Reference to User)
  - score: Integer
- **Methods**:
  - rate(): void
  - updateScore(newScore): void

## Relationships
- **User** to **Lesson**: One-to-Many (A user can upload multiple lessons)
- **Lesson** to **Comment**: One-to-Many (A lesson can have multiple comments)
- **User** to **Comment**: One-to-Many (A user can post multiple comments)
- **User** to **Favorite**: One-to-Many (A user can have multiple favorites)
- **Lesson** to **Favorite**: One-to-Many (A lesson can be favorited by multiple users)
- **User** to **Rating**: One-to-Many (A user can rate multiple lessons)
- **Lesson** to **Rating**: One-to-Many (A lesson can receive multiple ratings)
