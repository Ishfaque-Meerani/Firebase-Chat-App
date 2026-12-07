# Firebase-Chat-App
# Android Chat Application 💬

An Android-based real-time chat application developed using **Kotlin, Android Studio, Firebase Authentication, and Cloud Firestore**. The application allows users to register, log in, discover other registered users, and exchange messages through individual conversations.

## 📱 Project Overview

This project demonstrates the development of an Android messaging application with Firebase backend integration. It uses Firebase Authentication for user authentication and Cloud Firestore for storing user and chat-related information.

## ✨ Features

- **User Registration:** Create a new account using email and password.
- **User Login:** Authenticate existing users through Firebase Authentication.
- **User Listing:** Display registered users.
- **User Search:** Search for users within the application.
- **One-to-One Chat:** Start individual conversations with other users.
- **Real-Time Messaging:** Send and receive messages using Cloud Firestore snapshot listeners.
- **Message Timestamps:** Store timestamps with messages.
- **Chat Interface:** Display conversations using RecyclerView.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Kotlin | Android application development |
| Android Studio | Development environment |
| XML | User interface layouts |
| Firebase Authentication | User authentication |
| Cloud Firestore | Cloud database |
| RecyclerView | Display users and messages |
| Gradle | Build automation |

## 📂 Project Structure

```text
ChatApp/
│
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/chatapp/
│   │   │   │   ├── MainActivity.kt
│   │   │   │   ├── LoginActivity.kt
│   │   │   │   ├── RegisterActivity.kt
│   │   │   │   ├── ConversationActivity.kt
│   │   │   │   ├── MessageAdapter.kt
│   │   │   │   ├── UserAdapter.kt
│   │   │   │   ├── Message.kt
│   │   │   │   └── User.kt
│   │   │   │
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   ├── drawable/
│   │   │   │   └── values/
│   │   │   │
│   │   │   └── AndroidManifest.xml
│   │   │
│   │   └── test/
│   │
│   └── build.gradle.kts
│
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git
```

### 2. Open in Android Studio

- Open Android Studio.
- Select **Open**.
- Choose the downloaded project folder.
- Allow Gradle to sync.

### 3. Configure Firebase

This application requires a Firebase project.

1. Visit [Firebase Console](https://console.firebase.google.com/).
2. Create a Firebase project.
3. Register an Android application using the package name:

   `com.example.chatapp`

4. Download the `google-services.json` configuration file.
5. Place it inside the `app/` directory.
6. Enable Email/Password authentication in Firebase Authentication.
7. Create a Cloud Firestore database.
8. Configure appropriate Firestore security rules.

### 4. Run the Application

- Connect an Android device or start an emulator.
- Allow Gradle to finish syncing.
- Click the **Run** button in Android Studio.

## 🔥 Firebase Integration

The application uses two Firebase services:

**Firebase Authentication**
- Handles user registration.
- Handles email and password login.
- Manages authenticated user sessions.

**Cloud Firestore**
- Stores user information.
- Stores chat room participants.
- Stores individual messages.
- Uses snapshot listeners to receive database updates.

## 🔐 Security Notes

- Never upload passwords, private keys, or sensitive Firebase credentials.
- Configure Firestore Security Rules to ensure users can only access authorized data.
- Restrict Firebase API keys where applicable.
- Do not use unrestricted test-mode database rules in production.

## 🚀 Future Improvements

- Push notifications for incoming messages.
- Profile pictures and profile management.
- Online/offline user status.
- Message delivery and read receipts.
- Image and file sharing.
- Group conversations.
- Improved application security.

## 👨‍💻 Author

**Ishfaque Ahmed**

Computer Science Student

GitHub: [YOUR-GITHUB-PROFILE-LINK](https://github.com/YOUR-USERNAME)

---

⭐ If you find this project useful, feel free to explore the repository and provide feedback.

**Note:** This project is developed for educational and learning purposes.
