##Cybersecurity Awareness Chatbot

A C# Windows desktop application designed to promote cybersecurity awareness through interactive chatbot conversations, educational quizzes, task management and activity tracking.

Developed by: Precious Moloi
Module: PROG6221 – Programming 2A
Technology: C# | WPF | .NET 8

⸻

Project Overview

The Cybersecurity Awareness Chatbot is a desktop application developed to help users improve their understanding of common cybersecurity concepts and safer digital practices.

The application combines a chatbot interface with interactive learning and productivity features, creating a central environment where users can explore cybersecurity topics, participate in quizzes, manage tasks and review recorded activities.

Key Features

1. Chat Assistant

* Interactive chatbot interface.
* User message input and response display.
* Chat conversation layout.
* Animated video background.

2. Cybersecurity Quiz

* Interactive multiple-choice questions.
* Answer selection and quiz interaction.
* Educational cybersecurity assessment.

3. Task Assistant

* Task creation and management.
* Task descriptions and relevant details.
* Task-related activity tracking.

4. Activity Log

* Records application activities.
* Categorises activities, including Chat, Quiz and Task.
* Displays activity timestamps.
* Supports category filtering.
* Includes an option to clear recorded activities.

5. User Interface and Animations

* WPF desktop interface.
* Animated splash screen.
* Video backgrounds.
* Custom interface elements and navigation.

Technology Stack

Technology	Purpose
C#	Application logic
WPF	Desktop user interface
.NET 8	Application framework
XAML	Interface design and layouts
CommunityToolkit.Mvvm	MVVM toolkit dependency
Microsoft Cognitive Services Speech	Speech services dependency
Visual Studio 2022	Development environment

Application Architecture

The project uses a modular structure, separating the main application window from individual application features.

ChatBotApplication/
│
├── ChatBotApplication/
│
├── Converter/
│   ├── BoolToAlignmentConverter.cs
│   └── BoolToBubbleColorConverter.cs
│
├── images/
│   ├── abstract.mp4
│   ├── vvi.mp4
│   └── Interface image assets
│
├── ActivityLogView.xaml
├── ActivityLogView.xaml.cs
│
├── ChatView.xaml
├── ChatView.xaml.cs
│
├── MainWindow.xaml
├── MainWindow.xaml.cs
│
├── QuizView.xaml
├── QuizView.xaml.cs
│
├── SplashScreen.xaml
├── SplashScreen.xaml.cs
│
├── TaskView.xaml
├── TaskView.xaml.cs
│
├── Task.cs
│
├── App.xaml
├── App.xaml.cs
│
├── ChatBotApplication.csproj
└── ChatBotApplication.sln

Getting Started

Prerequisites

* Windows operating system.
* Visual Studio 2022.
* .NET 8 SDK.
* Git.

Installation

1. Clone the repository

git clone https://github.com/PreciousMoloi/ChatBotApplication.git

2. Open the solution

Open ChatBotApplication.sln in Visual Studio 2022.

3. Restore NuGet packages

dotnet restore

4. Build the application

dotnet build -c Release

5. Run the application

dotnet run --project ChatBotApplication.csproj

The application is a Windows-specific WPF desktop project and must be run in a compatible Windows environment.

Screenshots

Application screenshots will be added here after capturing the running application.

Application Component	Screenshot
Splash Screen	To be added
Chat Assistant	To be added
Cybersecurity Quiz	To be added
Task Assistant	To be added
Activity Log	To be added

Learning Outcomes

Through this project, I gained practical experience in:

* Developing desktop applications using C# and WPF.
* Designing user interfaces using XAML.
* Implementing event-driven programming.
* Organising application functionality into reusable components.
* Working with collections and application state.
* Implementing interactive user interfaces.
* Integrating visual assets and multimedia elements.

Future Improvements

Potential areas for further development include:

* Persistent storage for tasks and activity records.
* Expanded cybersecurity learning content.
* Enhanced chatbot intelligence and response handling.
* Improved accessibility and user experience.
* Automated application testing.

Author

Precious Moloi

Aspiring Software Developer | Software Development Graduate

* GitHub: PreciousMoloi
* LinkedIn: Precious Moloi
* Portfolio: View Portfolio

⸻

This project was developed as part of my software development learning journey, demonstrating practical application of C#, object-oriented programming and desktop application development.
