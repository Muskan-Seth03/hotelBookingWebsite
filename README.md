# Hotel Booking Website

A full-stack web application for hotel booking management, built with Spring Boot backend and React frontend.

## Features

- **User Authentication**: Secure login and registration for customers and managers
- **Hotel Management**: View and manage hotel information
- **Room Management**: Browse available rooms with details
- **Booking System**: Make, view, and manage hotel bookings
- **Dashboard**: Separate dashboards for customers and managers
- **Responsive Design**: Modern, user-friendly interface

## Tech Stack

### Backend
- **Java 17**
- **Spring Boot** (Web, Security, Data JPA)
- **Maven** for dependency management
- **H2 Database** (configurable in application.properties)
- **Spring Security** with JWT authentication

### Frontend
- **React** with JavaScript
- **Node.js** and npm for package management
- **CSS** for styling

## Prerequisites

- Java 17 or higher
- Node.js 16 or higher
- Maven 3.6 or higher

## Installation

### Backend Setup

1. Navigate to the Backend directory:
   ```bash
   cd Backend
   ```

2. Install dependencies and build the project:
   ```bash
   mvn clean install
   ```

3. Run the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```

The backend will start on `http://localhost:8080`.

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

The frontend will start on `http://localhost:3000`.

## Usage

1. Open your browser and go to `http://localhost:3000`
2. Register as a new user or login with existing credentials
3. Browse hotels and rooms
4. Make bookings as a customer
5. Manage hotels, rooms, and bookings as a manager

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration

### Hotels
- `GET /api/hotels` - Get all hotels
- `POST /api/hotels` - Create a new hotel (Manager only)
- `GET /api/hotels/{id}` - Get hotel by ID
- `PUT /api/hotels/{id}` - Update hotel (Manager only)
- `DELETE /api/hotels/{id}` - Delete hotel (Manager only)

### Rooms
- `GET /api/rooms` - Get all rooms
- `POST /api/rooms` - Create a new room (Manager only)
- `GET /api/rooms/{id}` - Get room by ID
- `PUT /api/rooms/{id}` - Update room (Manager only)
- `DELETE /api/rooms/{id}` - Delete room (Manager only)

### Bookings
- `GET /api/bookings` - Get all bookings
- `POST /api/bookings` - Create a new booking
- `GET /api/bookings/{id}` - Get booking by ID
- `PUT /api/bookings/{id}` - Update booking
- `DELETE /api/bookings/{id}` - Delete booking

## Project Structure

```
hotelBookingWebsite/
├── Backend/
│   ├── src/main/java/com/hotelbooking/
│   │   ├── config/          # Configuration classes
│   │   ├── controller/      # REST controllers
│   │   ├── model/           # Entity models
│   │   ├── repository/      # Data repositories
│   │   ├── service/         # Business logic services
│   │   └── security/        # Security configurations
│   ├── src/main/resources/
│   │   └── application.properties
│   └── pom.xml
└── frontend/
    ├── public/
    ├── src/
    │   ├── pages/           # React components
    │   ├── App.js
    │   ├── index.js
    │   └── style.css
    └── package.json
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Repository

[GitHub Repository](https://github.com/Muskan-Seth03/hotelBookingWebsite)