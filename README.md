# Car Rental Management System

## Project Overview

This project is a Car Rental Management System developed in Java for the Data Structures .

The system is designed to manage cars, rentals, returns, and customer bookings. It allows users to add cars, search for available cars, rent and return vehicles, and manage waiting lists.

The main focus of this project is applying data structures to a practical problem. I used a Singly Linked List to manage car information and a Queue to organize customer bookings.

## Data Structures Used

### 1. Singly Linked List

I used a Singly Linked List to store and manage the cars in the system.

Each car contains information such as its ID, model, plate number, daily rental price, and availability status.

The linked list supports the following operations:

- Adding new cars
- Displaying all cars
- Searching for a car by ID
- Counting cars based on their type (Sedan or SUV)
- Finding the car with the highest daily rental price

I chose a Singly Linked List because the number of cars is not fixed. It allows me to add new cars without defining a specific size in advance.

### 2. Queue

I used a Queue to manage customer bookings when a requested car is already rented.

The Queue follows the FIFO (First In, First Out) principle, meaning the customer who joins the waiting list first will be served first.

The Queue supports the following operations:

- Adding customers to the waiting list
- Displaying waiting bookings
- Counting bookings based on car type
- Canceling waiting bookings
- Calculating the average price of waiting bookings

When a rented car is returned, the system checks the waiting list and assigns the car to the first customer waiting for it.

Using a Queue helps keep the booking process organized and ensures customers are served in the correct order.

## System Features

The system provides the following features:

- Add and display cars
- Search for cars by ID
- Search available cars by type and price
- Count cars by type
- Find the car with the highest daily price
- Rent and return cars
- Display rented cars
- Add customers to waiting lists
- Display and count waiting bookings
- Cancel waiting bookings
- Calculate average booking prices
- Search for customer bookings

## Technologies Used

- Java
- Singly Linked List
- Queue
- Object-Oriented Programming (OOP)

## Project Classes

The project includes the following classes:

- `Car`: Stores car information.
- `Customer`: Stores customer details.
- `Booking`: Stores rental booking information.
- `Node<E>`: Represents a node used in the linked structures.
- `SinglyLinkedList<E>`: Manages the list of cars.
- `LLQueue<E>`: Manages waiting bookings.
- `CarManagementSystem`: Handles the main rental operations.
- `Main`: Runs the program and displays the menu.

## UML Class Diagram

The UML diagram shows the classes used in the project and the relationships between them.

[View UML Class Diagram](UML_car_management_system.pdf)

## What I Learned

Through this project, I practiced implementing data structures in Java and using them to manage information.

I learned how to work with linked lists, queues, and their operations, including searching, traversing, enqueueing, and dequeueing.

I also practiced using Object-Oriented Programming concepts to organize the system into different classes.

## Course Information

- Course: Data Structures (CS212T)
- Project: Car Rental mming Language: Java
