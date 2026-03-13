# Zeggie Music Player

An American flag-themed web-based music player, built as a university test project at the Universidad de San Buenaventura, Colombia.

## Description

Zeggie Music Player is a full-stack web application that allows users to register, log in, and manage their personal music libraries and playlists. The player features an American flag-inspired color scheme (deep blues and reds) and provides standard music playback controls including play/pause, forward, backward, a seekable progress bar, and time tracking.

## Tech Stack

### Frontend
- **HTML5** - Semantic markup for the player UI, login, and song upload pages
- **CSS3** - Custom styling with an American flag color palette (navy blue `#2a4679` and red `rgba(175, 40, 22)` tones), flexbox layout, and CSS transitions
- **Vanilla JavaScript (ES6)** - Client-side logic using the Fetch API for AJAX requests, `sessionStorage` for session handling, and the Web Audio API (`Audio` object) for music playback
- **Font Awesome 5.7.2** - Icons for player controls and navigation

### Backend
- **PHP** - REST-style API endpoints for user management, song CRUD operations, playlist handling, and file uploads
- **MySQL / MariaDB** - Relational database (`AplicacionSuperCool`) with a normalized schema
- **MySQLiManager** - A custom PHP database abstraction library (by Pabhoz) wrapping MySQLi for simplified CRUD operations

## Features

- User registration and login with session persistence via `sessionStorage`
- Personal music library per user
- Playlist creation and management (public/private playlists with collaborator support)
- Song upload functionality
- Music playback with play/pause, skip forward/backward, and seekable progress bar
- Real-time time display (current and total duration)
- Responsive top navigation bar with menu sections: My Playlists, My Library, My Subscriptions
- CORS-enabled API for cross-origin requests

## Database Schema

The MySQL database `AplicacionSuperCool` contains the following tables:

| Table                  | Description                                      |
|------------------------|--------------------------------------------------|
| `users`                | User accounts (email, username, password)        |
| `songs`                | Song metadata (title, duration, format, file)    |
| `artists`              | Artist information (name, artist name, age)      |
| `albums`               | Album information (name, song count, release date)|
| `playlists`            | User playlists (name, owner, public/private)     |
| `libraries`            | Many-to-many: users and their saved songs        |
| `playlists_has_songs`  | Many-to-many: playlists and their songs          |
| `albums_has_artists`   | Many-to-many: albums and artists                 |
| `songs_has_albums`     | Many-to-many: songs and albums                   |
| `songs_has_artists`    | Many-to-many: songs and artists                  |
| `collaborators`        | Many-to-many: playlists and collaborating users  |

## Project Structure

```
ZeggieMusicPlayer/
├── ZeggieMusicPlayer/              # Frontend application
│   ├── index.html                  # Main music player page
│   ├── login.html                  # Login and sign-up page
│   ├── songupload.html             # Song upload form
│   ├── css/
│   │   ├── main.css                # Player styles (American flag theme)
│   │   ├── main.css.map            # CSS source map
│   │   ├── login.css               # Login page styles
│   │   └── fontawesome-free-5.7.2-web/  # Font Awesome icon library
│   ├── src/
│   │   ├── app.js                  # Main app logic, session handling, playlist/library init
│   │   ├── login.js                # Login/sign-up form handling and API calls
│   │   ├── upload.js               # Song upload and file handling logic
│   │   └── models/
│   │       └── MusicPlayer.js      # MusicPlayer class (Audio playback, progress bar, controls)
│   └── assets/
│       ├── songs/                  # Sample MP3 files (Redbone, Smooth Criminal, Without Me)
│       ├── covers/                 # Album cover images
│       ├── bgs/                    # Background images
│       └── loaders/                # Loading animation (GIF)
│
└── ZeggieMusicPlayerServer/        # Backend API
    ├── users.php                   # User endpoints (login, signup, select, getMyInfo)
    ├── songs.php                   # Song endpoints (select, insert, playlist songs)
    ├── uploads.php                 # File upload endpoint
    ├── headers.php                 # CORS headers configuration
    ├── db/
    │   ├── localhost.sql           # Database schema and seed data
    │   └── MER.mwb                # MySQL Workbench model (ER diagram)
    └── libs/
        └── Pabhoz/
            └── MySQLiManager/      # Custom MySQLi wrapper library
                ├── MySQLiManager.php
                ├── README.md
                └── example.php
```

## Prerequisites

- **Web server** with PHP support (e.g., Apache via XAMPP, WAMP, or MAMP)
- **PHP 7.2+** with the MySQLi extension enabled
- **MySQL / MariaDB** database server

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/ZeggieMusicPlayer.git
   ```

2. **Set up the database:**
   - Open phpMyAdmin or a MySQL client.
   - Import the SQL file located at `ZeggieMusicPlayerServer/db/localhost.sql`. This will create the `AplicacionSuperCool` database with all required tables and sample user data.

3. **Configure the backend:**
   - Place the `ZeggieMusicPlayerServer` folder inside your web server's document root (e.g., `htdocs` for XAMPP).
   - If needed, update the database credentials in `songs.php`, `users.php`, and `uploads.php` (default: host `localhost`, user `root`, password empty).

4. **Configure the frontend:**
   - Update the server URL constants in the following files to match your local server path:
     - `ZeggieMusicPlayer/src/app.js` — `usersServer` and `songsServer` variables
     - `ZeggieMusicPlayer/src/login.js` — `servidor` variable
     - `ZeggieMusicPlayer/src/upload.js` — `songsServer` variable

5. **Run the application:**
   - Open `ZeggieMusicPlayer/login.html` in a web browser to register or log in.
   - After logging in, you will be redirected to the main music player at `index.html`.

## API Endpoints

### Users (`users.php?ejecute=<action>`)

| Action       | Method | Description                        |
|--------------|--------|------------------------------------|
| `select`     | GET    | List users (optional `username` filter) |
| `login`      | POST   | Authenticate a user               |
| `signup`     | POST   | Register a new user               |
| `getMyInfo`  | GET    | Get user profile with library and playlists |

### Songs (`songs.php?ejecute=<action>`)

| Action           | Method | Description                          |
|------------------|--------|--------------------------------------|
| `select`         | GET    | List songs (optional `title` filter) |
| `insert`         | POST   | Add a new song                       |
| `selectplaylist` | GET    | List all playlists                   |
| `playlistsongs`  | GET    | Get songs in a playlist by `playlists_id` |

### Uploads (`uploads.php?ejecute=<action>`)

| Action       | Method | Description              |
|--------------|--------|--------------------------|
| `uploadsong` | POST   | Upload a song file       |

## License

This project was created for educational purposes at the Universidad de San Buenaventura, Cali, Colombia.
