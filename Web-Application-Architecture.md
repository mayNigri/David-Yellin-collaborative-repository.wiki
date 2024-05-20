### Web Application Architecture Using React and Firebase

#### 1. Client Layer (Frontend)
- **Technologies**: React.js
- **Description**: Manages the presentation and user interactions within the web application. React handles the dynamic rendering of components based on user actions and data received from Firebase.

#### 2. Backend Services
- **Technologies**: Firebase
  - **Firebase Authentication**: Manages user authentication including sign-up, login, and user management.
  - **Firestore Database**: A NoSQL database used to store and synchronize app data such as user profiles, lesson details, and comments in real-time across all clients.
  - **Firebase Storage**: Manages file storage for lesson videos, images, and documents.
  - **Firebase Functions**: Provides a serverless framework to run backend code in response to events triggered by Firebase features and HTTPS requests.

#### 3. API Integration
- **Technologies**: Firebase SDK
- **Description**: Provides direct integration from the client layer to Firebase services, using the Firebase SDK for efficient interaction with Firebase features.

![Web Application Architecture v2](https://github.com/mayNigri/David-Yellin-collaborative-repository/assets/35052574/82254c90-d8d3-4260-842e-a7b59ac1851d)

