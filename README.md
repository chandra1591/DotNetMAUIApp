# DotNet MAUIApp
## .NET MAUI CRUD Application Overview

This project is a cross-platform CRUD (Create, Read, Update, Delete) application built using .NET MAUI and follows the MVVM (Model–View–ViewModel) architectural pattern.
The app supports offline data storage using a local database and online synchronization using a Web API service.

It is designed to run on Android, iOS, Windows, and macOS from a single codebase

## Architecture
The application follows MVVM, which ensures clean separation of concerns:
- **Model** – Represents data and business logic.
- **View** – The user interface (UI) components . UI (XAML pages).
- **ViewModel** – Acts as a bridge between the Model and View, handling data binding and commands.

## Benefits:
- Improved testability
- Enhanced maintainability
- Separation of UI and business logic
- Easier collaboration among developers and designers

## Features
- ✔️ Create, Read, Update, Delete (CRUD) operations
- ✔️ Local database support (offline mode)
- ✔️ Web API integration (online mode)
- ✔️ MVVM architecture
- ✔️ Data binding & commands
- ✔️ Dependency Injection
- ✔️ Cross-platform support
