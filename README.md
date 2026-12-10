# PomodoroApp

PomodoroApp is a Windows desktop application for organizing tasks and managing focused work sessions with the Pomodoro technique.

![PomodoroApp application screenshot](ToDoApp/Assets/pomodoroapp.png)

## Features

- Start and restart work and break timers.
- Add tasks, mark them complete, and delete them.
- Save tasks in MongoDB so they persist between app sessions.
- Customize work and break durations.
- Switch between light and dark themes.

## Requirements

- Windows (the application uses WPF).
- .NET 11 SDK.
- A MongoDB deployment, either local or hosted.

## Configure MongoDB

The app reads the `MongoDBConnectionString` setting from `appsettings.json` in its current working directory. When running from the project directory, create `ToDoApp/appsettings.json` with the following structure:

```json
{
  "ConnectionStrings": {
    "MongoDBConnectionString": "mongodb+srv://<username>:<password>@<cluster>/<options>"
  }
}
```

Replace the placeholder with your MongoDB connection string. The app uses the `PomodoroDatabase` database and the `TodoList` collection. Make sure the MongoDB user has permission to read and write to that database.

Keep the connection string private. Do not commit `appsettings.json` or publish it in screenshots or logs.

## Build and run

From the repository root, restore dependencies and run the app:

```powershell
dotnet restore .\ToDoApp\PomodoroApp.csproj
dotnet run --project .\ToDoApp\PomodoroApp.csproj
```

To create a Release build:

```powershell
dotnet build .\ToDoApp\PomodoroApp.csproj --configuration Release
```

When launching a built executable, make sure `appsettings.json` is available in its current working directory.

## Project structure

```text
ToDoApp/
├── Assets/       Application images and icons
├── Models/       Task data model
├── Services/     Application and settings services
├── ViewModels/   Timer, task, and settings logic
└── Views/        WPF pages and windows
```

## Technology

- C# and WPF
- .NET 11 for Windows
- MongoDB.Driver for task persistence
- WPF-UI for the interface
