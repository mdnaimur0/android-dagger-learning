# SimpleDagger

A simple Android application to learn the implementation of **Dagger 2** for Dependency Injection, following the **MVVM** (Model-View-ViewModel) architectural pattern.

> **Note:** I worked on this project in 2023, but it is being hosted here in 2026 as a reference.

## Features
- Fetches user data from [JSONPlaceholder API](https://jsonplaceholder.typicode.com/).
- Uses **Dagger 2** for dependency management (Modules, Components, and custom ViewModel Factory).
- Implements **MVVM** architecture with **Data Binding**.
- Utilizes **RxJava 2** for asynchronous operations and network calls.

## Tech Stack
- **Language:** Java
- **DI:** Dagger 2
- **Networking:** Retrofit 2, GSON
- **Reactive Programming:** RxJava 2, RxAndroid
- **Architecture:** MVVM, LiveData, ViewModel, Repository Pattern
- **UI:** Android Jetpack (Data Binding, ConstraintLayout, Material Components)

## Project Structure
- `di/`: Contains Dagger components and modules for providing dependencies (Network, Context, ViewModels).
- `model/`: Data models for API responses.
- `remote/`: Retrofit service interface for API endpoints.
- `repository/`: Single source of truth for data.
- `viewmodel/`: Logic for handling UI data and state.
- `MainActivity.java`: The main entry point displaying user information.
