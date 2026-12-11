# Dish Dash — Android Recipe App

Dish Dash is an Android app for discovering recipes, exploring meal categories, and saving meals to your favorites or calendar. It is built with Java using the **Model–View–Presenter (MVP)** architectural pattern.

---

## 📱 Features

- **Discover recipes** — Browse meal categories and find a featured random meal
- **Recipe details** — View meal instructions, ingredients, and YouTube videos
- **Flexible search** — Find meals by category, country/area, or ingredient
- **Favorites** — Save meals for quick access
- **Meal calendar** — Plan meals and view them by date
- **Authentication** — Sign in or register with email and password, or continue with Google
- **Guest access** — Browse the app without signing in
- **Cloud sync** — Sync favorites and calendar meals for signed-in users
- **Connectivity awareness** — Detect network changes and show an offline screen

---

## 📸 Screenshots

Add your app screenshots to the `screenshots/` folder, then replace these filenames with the names of your images.

| | | |
|:---:|:---:|:---:|
| <img src="screenshots/home.png" width="250" alt="Home screen"> | <img src="screenshots/search.png" width="250" alt="Search screen"> | <img src="screenshots/meal-details.png" width="250" alt="Meal details screen"> |
| <img src="screenshots/favorites.png" width="250" alt="Favorites screen"> | <img src="screenshots/calendar.png" width="250" alt="Meal calendar screen"> | <img src="screenshots/profile.png" width="250" alt="Profile screen"> |
| <img src="screenshots/sign-in.png" width="250" alt="Sign-in screen"> | <img src="screenshots/sign-up.png" width="250" alt="Sign-up screen"> | |

---

## 🏗️ Architecture

The app follows the **MVP (Model–View–Presenter)** pattern:

```
View  ⇄  Presenter  →  Repository  →  Data sources
                                  ├── Retrofit / TheMealDB
                                  ├── Room
                                  └── Firebase
```

- **View** — Activities and Fragments display the UI and forward user actions
- **Presenter** — Coordinates screen behavior and updates the View
- **Repository and data sources** — Coordinate remote meal data and local or cloud persistence

---

## 🗂️ Project Structure

```
Dish-Dash/
├── app/
│   └── src/main/
│       ├── java/com/example/dishdash/
│       │   ├── auth/             # Authentication
│       │   ├── data/             # Models, data sources, and repositories
│       │   ├── db/               # Room database and DAOs
│       │   ├── network/          # Retrofit API configuration
│       │   ├── presentation/     # Views and presenters
│       │   └── utilites/         # Shared utilities
│       └── res/                  # Layouts, drawables, menus, and app resources
├── build.gradle
└── settings.gradle
```

---

## 🌐 Networking and Data

- Meal and category data is retrieved from [TheMealDB](https://www.themealdb.com/) using Retrofit and Gson.
- **Room** stores favorite meals and calendar entries locally.
- **Firebase Authentication** provides account sign-in, while **Cloud Firestore** supports syncing favorites and calendar meals.
- **RxJava 3** is used to handle asynchronous API requests.

---

## 🧰 Built With

- Java 11
- Android SDK
- Retrofit and Gson
- RxJava 3
- Room
- Firebase Authentication and Cloud Firestore
- Glide
- Material Components
- Android Navigation Component

---

## ⚙️ Requirements

| | |
|---|---|
| Platform | Android 7.0+ (API 24+) |
| Language | Java 11 |
| IDE | Android Studio |
| Recipe data | [TheMealDB](https://www.themealdb.com/) |
| Authentication and cloud data | Firebase |

---

## 🚀 Getting Started

1. Clone this repository.
2. Open the project in Android Studio and allow Gradle to sync.
3. Configure a Firebase project and its Android app if using your own Firebase credentials.
4. Run the `app` configuration on an emulator or Android device.
