# Smart Face Detection

Face Detection Web Application Using Clarifai API

## Overview

Smart Face Detection is a full-stack web application that detects human faces in images using artificial intelligence and computer vision techniques. Users can submit image URLs and receive face detection results through an interactive web interface.

## Features

* Face detection from image URLs
* User registration and authentication
* User activity tracking
* Responsive user interface
* API integration for face recognition
* Real-time detection results

## Technologies Used

### Frontend

* React.js
* HTML5
* CSS3
* JavaScript

### Backend

* Node.js
* Express.js

### Database

* PostgreSQL

### API

* Clarifai Face Detection API

## Requirements

* Node.js 18+
* PostgreSQL
* npm

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd Smart-Face-Detection
```

### Install Frontend Dependencies

```bash
npm install
```

### Install Backend Dependencies

```bash
cd server
npm install
```

#Run Application

```bash
npm start
```

# Project Structure

```text
Smart-Face-Detection/
│
├── client/
│   ├── src/
│   ├── public/
│
├── server/
│   ├── controllers/
│   ├── routes/
│   ├── database/
│
├── package.json
└── README.md
```

## How It Works

1. Register or log in to the application.
2. Paste an image URL into the input field.
3. Submit the image for analysis.
4. The application sends the image to the face detection API.
5. Detected faces are highlighted and displayed to the user.

# Future Enhancements

* Image upload from local device
* Multiple face detection support
* Face recognition features
* Enhanced user dashboard

