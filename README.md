# PeerTutor (`peer-tutor-app`)

A cross-platform mobile and web peer-tutoring marketplace built with **Expo (React Native)** and **Firebase** that connects university students with peer tutors for their academic modules.

> *"Find trusted tutors for your modules"*

## Overview

PeerTutor supports three user roles—**Student**, **Tutor**, and **Admin**—with role-based authentication, tutor discovery and booking, real-time messaging, study task planning, tutor verification, and platform moderation.

### Key Features

#### Authentication & Role-Based Routing
- Email/password sign-in and registration via Firebase Authentication with persistent sessions (`AsyncStorage`).
- Users sign up as a **Student** (`I need a tutor`) or **Tutor** (`I want to tutor`), with optional faculty information.
- Automatic routing to the Student (`/(student)`), Tutor (`/(tutor)`), or Admin (`/admin`) experience based on the user's Firestore profile role.

#### Student Experience (`src/app/(student)/`)
- **Home Dashboard (`index.tsx`)**: Personalized greeting, module search bar, subject-area filter chips (`IT`, `Business`, `Engineering`), **My Modules** management (save/remove study modules), featured tutors, and upcoming study deadlines.
- **Tutor Search & Favourites (`search.tsx`)**: Search tutors by module/name, filter by subject category (`IT`, `Business`, `Engineering`) or favourites, and toggle favourite tutors.
- **Tutor Profile & Booking (`tutor-profile.tsx`)**: View tutor details, verified status, upcoming availability slots, student reviews (create, edit, delete), start a chat conversation, or book a tutoring session.
- **Bookings (`bookings.tsx`)**: View `upcoming`, `past`, and `all` session bookings and cancel bookings.
- **Study Planner (`planner.tsx`)**: Create, edit, filter (`all`, `upcoming`, `done`), and track assignments, exams, quizzes, and projects with due dates and priority levels.
- **Messages (`messages.tsx`) & Profile (`profile.tsx`)**: Conversation list and student profile management with logout.

#### Tutor Experience (`src/app/(tutor)/`)
- **Dashboard (`(tabs)/tutor.tsx`)**: Overview of tutor bookings and verification status.
- **Requests (`(tabs)/requests.tsx` & `RequestDetails.tsx`)**: Review incoming booking requests, accept/update statuses, or propose reschedules.
- **Availability (`(tabs)/availability.tsx`)**: Add, update, and delete available tutoring time slots.
- **Sessions (`(tabs)/sessions.tsx`)**: Manage scheduled sessions and mark sessions as completed.
- **Messages (`(tabs)/messages.tsx`) & Profile (`(tabs)/profile.tsx`)**: Chat with students and edit tutor profile/subjects (`tutor-profile-form.tsx`).
- **Verification (`tutor-document-upload.tsx`, `tutor-verification-status.tsx`)**: Submit verification documents and track approval status.

#### Real-Time Chat (`src/app/chat/[conversationId].tsx`)
- Real-time messaging powered by Cloud Firestore (`conversations` and `messages` subcollections).
- Send text messages, file attachments (`expo-document-picker`), and images (`expo-image-picker`).
- Long-press own messages to delete and report users/messages.

#### Admin Experience (`src/app/admin/`)
- **Dashboard (`index.tsx`)**: Platform statistics (users, tutors, pending verifications, reports) and recent admin activity.
- **Verifications (`verifications.tsx`)**: Inspect submitted tutor verification requests and approve or reject applicants with feedback.
- **User Management (`users.tsx`)**: Browse users, update account status, or delete users.
- **Reports (`reports.tsx`)**: Review, update, and manage user/chat reports.

## Tech Stack

- **Framework**: [Expo](https://expo.dev) (`~57.0.26`) with [Expo Router](https://docs.expo.dev/router/introduction/) (file-based routing, typed routes)
- **Core**: React (`19.2.3`), React Native (`0.86.3`), React Native Web, TypeScript
- **Backend Services**: [Firebase](https://firebase.google.com/) (`firebase ^12.19.0`)
  - Firebase Authentication (`AsyncStorage` persistence)
  - Cloud Firestore (with rules in [firestore.rules](./firestore.rules))
  - Firebase Storage
- **UI & Device APIs**: `@expo/vector-icons` (Ionicons), `@react-native-community/datetimepicker`, `expo-document-picker`, `expo-image-picker`, `react-native-safe-area-context`

## Project Structure

```text
src/
├── app/
│   ├── _layout.tsx                  # Root stack navigator
│   ├── index.tsx                    # Entry redirect to /login
│   ├── login.tsx                    # Sign-in screen
│   ├── register.tsx                 # Registration screen (student / tutor)
│   ├── chat/[conversationId].tsx    # Real-time chat detail screen
│   ├── (student)/                   # Student tabs & screens (home, search, bookings, messages, profile, planner, tutor-profile)
│   ├── (tutor)/                     # Tutor stack & tabs (dashboard, requests, availability, sessions, messages, profile, verification)
│   └── admin/                       # Admin tabs (dashboard, reports, verifications, users)
├── components/
│   ├── admin/                       # Admin dashboard & verification components
│   ├── chat/                        # ConversationItem & MessageBubble
│   └── ui/                          # Shared UI components (AppButton, AppInput, Avatar, VerifiedBadge)
├── contexts/
│   └── AuthContext.tsx              # Auth context provider
├── hooks/
│   ├── useCurrentUser.ts            # Firebase auth & Firestore profile hook
│   └── useStudentFavourites.ts      # Student favourite tutors hook
├── services/                        # Firebase service modules (auth, tutor, booking, chat, review, studyTask, savedModule, favourite, verification, admin, reports, users)
├── theme/
│   └── colors.js                    # App color palette
└── firebase.js                      # Firebase app, Auth, Firestore, and Storage setup
```

## Firestore Collections

The application uses the following Cloud Firestore collections:

- `users`: User accounts and roles (`student`, `tutor`, `admin`)
- `tutors`: Tutor profiles, hourly rates, verification flags, and aggregate ratings
- `tutorSubjects`: Subject/module mappings per tutor
- `availability`: Tutor time slots and booking status
- `bookings`: Session bookings and reschedule proposals
- `reviews`: Student ratings and comments for tutors
- `favourites`: Student favourite tutor bookmarks
- `savedModules`: Student saved module bookmarks
- `studyTasks`: Student study planner tasks and deadlines
- `conversations` (and `messages` subcollection): Real-time chat threads and attachments
- `verificationRequests` / `verifications`: Tutor verification submissions and decisions
- `reports`: Moderation reports
- `notifications`: Booking and verification notifications

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure Firebase environment variables

Create a `.env` file in the project root with your Firebase project credentials:

```env
EXPO_PUBLIC_FIREBASE_API_KEY=your_api_key
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
EXPO_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket
EXPO_PUBLIC_FIREBASE_APP_ID=your_app_id
```

### 3. Start the app

```bash
npm start
```

Or launch directly on a specific target:

```bash
npm run android   # Start on Android emulator / device
npm run ios       # Start on iOS simulator
npm run web       # Start in web browser
```

### 4. Linting

```bash
npm run lint
```

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.
