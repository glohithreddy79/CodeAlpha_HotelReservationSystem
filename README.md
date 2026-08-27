# Hotel Reservation System

A Java console-based hotel reservation system developed as part of my CodeAlpha Java internship projects.

## 📌 Project Overview

The Hotel Reservation System is a console-based application that allows users to search for available hotel rooms, make reservations, view reservation details, cancel bookings, and manage reservation data.

The system also checks room availability based on check-in dates and number of nights to prevent overlapping bookings.

## ✨ Features

- Search available hotel rooms
- Support multiple room categories
- Standard, Deluxe, and Suite rooms
- Display room prices per night
- Book hotel rooms
- Validate guest names and user input
- Validate check-in dates
- Specify number of nights
- Check room availability for selected dates
- Prevent overlapping reservations
- Calculate total booking amount
- Simulate payment confirmation
- Generate unique reservation IDs
- View reservation details
- List all reservations
- Cancel reservations
- Simulate payment refund on cancellation
- Save reservations to a file
- Load saved reservations when the application starts

## 🛠️ Technologies Used

- Java
- Object-Oriented Programming (OOP)
- Classes and Objects
- Enum
- Java Collections (`ArrayList`, `LinkedHashMap`, `List`, `Map`)
- File Handling (`FileReader`, `FileWriter`, `BufferedReader`, `PrintWriter`)
- Date and Time API (`LocalDate`, `LocalDateTime`)
- Exception Handling
- Console-based User Input using `Scanner`

## 🏨 Room Categories

The system provides three room categories:

- Standard - Rs. 2,500 per night
- Deluxe - Rs. 4,000 per night
- Suite - Rs. 6,500 per night

## 📂 Project Structure

CodeAlpha_HotelReservationSystem/
└── src/
    └── HotelReservationSystem.java

## ▶️ How to Run

Make sure Java 17 or later is installed.

### Compile

javac src/HotelReservationSystem.java

### Run

java -cp src HotelReservationSystem

## 📝 Reservation Management

Each reservation contains:

- Reservation ID
- Guest name
- Room number
- Check-in date
- Number of nights
- Total booking amount

Reservations are stored in `reservations.txt` so that saved bookings can be loaded when the application starts.

## 💳 Payment

The payment process is simulated for educational purposes.

To confirm a booking, the user enters:

PAY

No real payment or financial transaction is performed.

## ⚠️ Important

This project is an educational hotel reservation simulation.

It does not connect to a real hotel booking platform, process real payments, or provide real-time hotel availability.

## 🎯 Learning Outcomes

Through this project, I practiced:

- Java programming fundamentals
- Object-Oriented Programming
- Classes and objects
- Enums
- Collections and Maps
- File handling
- Exception handling
- Date and time handling
- Input validation
- Reservation management
- Data persistence
- Console-based application development

## 👩‍💻 Author

Gurram Lohith Reddy

GitHub: @lohithreddygurram

## 📚 Internship

Developed as part of my Java internship projects with CodeAlpha.
