# Music Player Backend 

A RESTful backend API for a Music Player application built using **Node.js**, **Express.js**, and **MongoDB**. The project implements secure authentication and role-based authorization for multiple user roles (**User** and **Artist**), allowing artists to upload music while users can access music content.

---

##  Features

*  JWT Authentication
*  Cookie-Based Authentication
*  Password Hashing with bcryptjs
*  Role-Based Authorization (User & Artist)
*  Music Upload Functionality
*  Image/File Upload Support with Multer
*  Cloud Storage Integration using ImageKit
*  MongoDB Database with Mongoose ODM
*  Environment Variable Management with dotenv
*  RESTful API Architecture

---

##  Tech Stack

* **Node.js**
* **Express.js**
* **MongoDB**
* **Mongoose**
* **JWT (jsonwebtoken)**
* **bcryptjs**
* **cookie-parser**
* **dotenv**
* **multer**
* **ImageKit**

---



---

##  Project Structure

```
└── 📁MusicPlayerBackend
    └── 📁src
        └── 📁controllers
            ├── auth.controller.js
            ├── music.controller.js
        └── 📁db
            ├── db.js
        └── 📁middlewares
            ├── auth.middleware.js
        └── 📁models
            ├── album.model.js
            ├── music.model.js
            ├── user.model.js
        └── 📁routes
            ├── auth.routes.js
            ├── music.routes.js
        └── 📁services
            ├── storage.service.js
        ├── app.js
    ├── .env
    ├── .gitignore
    ├── package-lock.json
    ├── package.json
    ├── README.md
    └── server.js
```

---

##  Installation

### Clone the repository

```bash
git clone https://github.com/your-username/music-player-backend.git
```


### Install dependencies

```bash
npm install
```

---

##  Environment Variables

Create a `.env` file in the root directory and add:

```env

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret_key

IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key

```

---

## ▶️ Run the Server

Development Mode:

```bash
npm run dev
```

Production Mode:

```bash
npm start
```

---

##  API Endpoints

### Authentication

| Method | Endpoint             | Description         |
| ------ | -------------------- | ------------------- |
| POST   | `/api/auth/register` | Register a new user |
| POST   | `/api/auth/login`    | Login user          |
| POST   | `/api/auth/logout`   | Logout user         |

---

### Music

| Method | Endpoint                     | Access        |
| ------ | -----------------------------| ------------- |
| POST   | `/api/music/upload`          | Artist Only   |
| GET    | `/api/music/`                | User & Artist |
| GET    | `/api/music/albums/:album-id`| User & Artist |

---

### Album

| Method | Endpoint            | Access        |
| ------ | ------------------- | ------------- |
| POST   | `/api/music/album`  | Artist Only   |
| GET    | `/api/music/albums` | User & Artist |

---

## 🔒 Authentication Flow

1. User registers or logs in.
2. JWT token is generated.
3. Token is stored in cookies.
4. Middleware verifies the token.
5. Role-based middleware checks permissions.
6. Artists can upload music and create albums.

---



---

## 👨‍💻 Author

**Vaibhav Raj Harsh**

---

## ⭐ If you found this project useful, don't forget to star the repository!
