# App Documentation: CountVS

## Introduction
This application enables users to create rooms for up to 5 people where they can accumulate and synchronize points. Each room is identified by a unique code that is shared with others to join the room. Data is stored persistently both in the cloud (for synchronization and multi-device access) and locally on the device.

## Objectives
- **Room Creation:** Users can create a room that generates a unique invitation code.
- **Join Rooms:** Users can join a room using the code, with a limit of 5 participants per room.
- **Points Management:** Users can add or subtract points in real time within a room.
- **Data Persistence:** Store data in the cloud for real-time updates and locally for offline access.

## Technologies Used

### Frontend: React Native (Expo)
- **React Native:** Allows you to develop native mobile applications for iOS and Android using JavaScript and React.
- **Expo:** Simplifies project setup, testing, and deployment, making it easier to work across platforms.

### Backend and Persistence: Firebase
- **Firebase:** No need to build your own backend, as Firebase provides a wide range of services including data storage, authentication, and cloud functions.
  - **Firestore:** A real-time NoSQL database that simplifies data storage and synchronization.
  - **Firebase Authentication (optional):** Manage user sign-ins and identities.
  - **Cloud Functions (optional):** Handle additional business logic on the server side.

## Why Use a NoSQL Database?
- **Flexible Schema:**  
  No need to define a fixed schema, allowing you to easily adapt as your data structure (rooms, users, and points) evolves.
- **Scalability:**  
  NoSQL databases like Firestore are designed to scale horizontally, accommodating a large number of users and data without complications.
- **Real-Time Updates:**  
  Firestore supports real-time data synchronization, ideal for collaborative apps where multiple users update data concurrently.
- **Easy Integration:**  
  Firebase provides SDKs and tools that integrate seamlessly with mobile applications, reducing the complexity of maintaining your own backend.

## Application Architecture

### App Flow
1. **Home & Room List:**  
   The app displays a list of rooms the user is part of, allowing quick access to room data.
2. **Room Creation:**  
   A user creates a room which generates a unique code for invitations.
3. **Invitation & Joining:**  
   The code is shared with others, allowing them to join the room (up to a maximum of 5 participants).
4. **Points Management:**  
   Inside the room, users can add or subtract points. These updates are synchronized in real time via Firestore.
5. **Local Persistence:**  
   A local copy of room data is saved on the device (using AsyncStorage) for offline access.

### Tools & Dependencies
- **React Navigation:** To manage navigation between different screens.
- **AsyncStorage:** For local data persistence.
- **Firebase SDK:** For integrating Firestore and other Firebase services.
