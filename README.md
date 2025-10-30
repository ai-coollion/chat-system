# Real Chat Website - .NET Core API & ReactJS

## Table of Contents

- [Description](#description)
- [Technologies Used](#technologies-used)
- [Features](#features)
- [SignalR Library](#signalr-library)
- [Layered Architecture](#layered-architecture)
- [Installation](#installation)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Description

Real Chat Website is a modern chat application that allows users to have real-time conversations with each other. The project is built using .NET Core for the backend API and ReactJS for the frontend.

The main focus of this project is to demonstrate the integration of the SignalR library, which enables real-time communication between clients and the server. Users can register, log in, send and receive messages in real time, and more.

## Technologies Used

### Backend (.NET Core)

- SignalR
- AutoMapper
- Authentication and Authorization (JWT)
- File Handling
- Cloudinary (Cloud Service)
- RESTful API

### Database

The project uses SQL Server as the database to store user information, chat messages, and related data. SQL Server provides robust data management capabilities and ensures data integrity.
Additionally, the project utilizes Cloudinary, a cloud service, to handle user profile photos. Cloudinary allows users to upload, store, and retrieve images easily.

### Frontend (ReactJS)

- Material UI
- Microsoft SignalR

## SignalR Library

SignalR is a real-time communication library for .NET that enables real-time functionality for web applications. It allows server-side code to push content to connected clients instantly. In this project, SignalR is utilized to achieve real-time chatting, enabling users to exchange messages seamlessly.

For more information about SignalR, visit the [SignalR documentation](https://docs.microsoft.com/en-us/aspnet/core/signalr/introduction).

## Layered Architecture

The .NET backend of this project is designed using a layered architecture to promote the separation of concerns and maintainability. The architecture typically consists of the following layers:

- Presentation Layer
- Business Layer
- Persistence Layer

The layered architecture helps organize the codebase and makes it easier to maintain and extend the project.

## Installation

To run this project locally, follow these steps:

1. Clone the repository: `git clone https://github.com/ai-visionary/real-chat-website.git`
2. Navigate to the project directory for both the backend and front end.
3. Install backend dependencies: `dotnet restore`
4. Start the backend server: `dotnet run`
5. Install frontend dependencies: `npm install`
6. Start the frontend development server: `npm start`
7. Open your browser and go to `http://localhost:3000` to access the website.


## Contributing

Contributions to this project are welcome! If you find any bugs or have suggestions for improvement, please feel free to open an issue or submit a pull request.

1. Fork the project.
2. Create your feature branch: `git checkout -b feature/my-new-feature`
3. Commit your changes: `git commit -am 'Add some feature'`
4. Push to the branch: `git push origin feature/my-new-feature`
5. Submit a pull request.
