# Movito

Movito is a native Android app for browsing movies and TV shows, with a social layer on top: accounts, personal lists, ratings, friends and real-time chat. The catalog comes from the TMDB API; accounts, data and messaging run on Firebase.

Built with Kotlin and Jetpack Compose, using an MVVM + repository structure and Hilt for dependency injection.

## Features

**Catalog**
- Home feed with movie and TV categories (popular, top rated, upcoming, now playing)
- "See more" lists for each category
- Movie details: overview, rating, trailer videos, cast, similar movies
- TV show details, including seasons and episodes
- Actor details with filmography
- Share a movie from its details screen

**Search**
- Search movies, TV shows and people
- Text search or voice search (Android speech recognition)
- Recent searches kept on the device

**Personal lists**
- Favorites, watched and watchlist
- Personal rating per title

**Accounts**
- Email/password sign-up and sign-in
- Password reset by email
- Profile with username, email, phone and a profile photo
- Edit profile

**Social**
- Search users and send friend requests
- Accept, decline or cancel a request
- Friend detail screen showing their lists and ratings

**Chat**
- One-to-one and group chats with real-time messages
- Create a group, add and remove members
- Push notifications for new messages (Firebase Cloud Messaging)

## Screens

Splash, login, sign-up, reset password, home, see more, movie details, TV show details, actor details, search, favorites, watched, watchlist, ratings, friends, friend detail, friend requests, add friend, chat list, chat detail, private chat, new private chat, new group, profile, edit profile.

## Tech stack

- **Language / UI:** Kotlin 2.0.20, Jetpack Compose (Material 3, Compose BOM 2024.12.01), Navigation-Compose, SplashScreen
- **Architecture:** MVVM with ViewModels + StateFlow/LiveData and a repository layer
- **DI:** Hilt (KAPT)
- **Networking:** Retrofit 2 + OkHttp + Gson against the TMDB REST API v3
- **Backend:** Firebase Authentication, Cloud Firestore, Cloud Messaging (FCM), Analytics
- **Local storage:** DataStore Preferences (session data, recent searches)
- **Other:** Coil for image loading, Kotlin Coroutines/Flow
- **SDK levels:** minSdk 24, targetSdk 35, compileSdk 36, JVM 17

## Project structure

```
app/src/main/java/com/example/myapplication/
├── ui/
│   ├── screens/            one package per screen (Screen + ViewModel)
│   │   ├── home/  details/  tvshowdetails/  search/  seeMore/
│   │   ├── favorites/  watched/  watchlist/  ratings/
│   │   ├── friends/  friendDetail/  friendsRequest/  addFriend/
│   │   ├── chats/  profileMainScreen/  splash/  services/
│   │   └── navigation/     NavGraph, auth nav graph, bottom bar
│   ├── commonComponents/   shared Compose components
│   └── theme/              colors, typography, theme
├── data/
│   ├── repositories/       friends, ratings, watchlist, watched
│   ├── remote/             TMDB service + API models
│   │   └── firebase/models user document model
│   └── local/              search preferences (DataStore)
├── utils/
└── appConstant/
```

## Firestore data model

Collections used by the app: `users`, `friends`, `friendRequests`, `chats`, `messages`, `notifications`, `favorites`, `watched`, `watchlist`, `ratings`. Profile photos are stored on the user document, so no Storage bucket is required.

## Getting started

### Requirements
- Android Studio (current release) with JDK 17
- An Android device or emulator running Android 7.0 (API 24) or newer
- A free TMDB API key: https://www.themoviedb.org/settings/api
- A Firebase project

### 1. TMDB API key
The build reads the key from a Gradle property. Put it in `local.properties` in the project root (this file is gitignored and must never be committed):

```properties
sdk.dir=/path/to/Android/sdk
TMDB_API_KEY=your_tmdb_api_key
```

### 2. Firebase
1. Create a Firebase project and add an Android app with the package name `com.example.myapplication`.
2. Enable **Authentication** (Email/Password provider), **Cloud Firestore** and **Cloud Messaging**.
3. Download `google-services.json` and place it in `app/`.
4. Add your debug and release SHA-1 fingerprints if you use Google services that require them.

### 3. Firestore rules
The app reads and writes the collections listed above per signed-in user. Set rules so each user can only read and write their own documents, and the friends and chats they belong to, before pointing the app at a real project.

### 4. Build and run
```bash
./gradlew assembleDebug          # build
./gradlew installDebug           # install on a connected device
```
Or open the project in Android Studio and press Run.

## License

MIT — see [LICENSE](LICENSE).
