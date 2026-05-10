# Music Streaming App

A modern music streaming application integrated with Spotify API, built with React Native for mobile and Express.js for backend.

## Features

- ✅ Spotify OAuth authentication
- ✅ Search and browse music
- ✅ Play music via Spotify
- ✅ Create and manage playlists
- ✅ Favorite/like songs
- ✅ Personalized recommendations
- ✅ User profiles
- ✅ Real-time notifications
- ✅ Cross-platform (iOS & Android)

## Tech Stack

### Frontend
- React Native
- Expo (for easier development)
- Redux for state management
- Axios for API calls

### Backend
- Node.js
- Express.js
- PostgreSQL
- JWT authentication
- Socket.io for real-time features

## Project Structure

```
music-streaming-app/
├── frontend/                 # React Native app
│   ├── src/
│   │   ├── screens/         # App screens
│   │   ├── components/      # Reusable components
│   │   ├── services/        # API services
│   │   ├── store/           # Redux store
│   │   └── utils/           # Utility functions
│   ├── app.json
│   └── package.json
├── backend/                  # Express.js API
│   ├── src/
│   │   ├── routes/          # API routes
│   │   ├── controllers/      # Route controllers
│   │   ├── models/          # Database models
│   │   ├── middleware/      # Express middleware
│   │   ├── services/        # Business logic
│   │   └── config/          # Configuration files
│   ├── .env.example
│   └── package.json
├── database/                 # SQL schemas
│   └── schema.sql
└── docs/                     # Documentation
```

## Getting Started

### Prerequisites
- Node.js 16+
- PostgreSQL 12+
- Spotify Developer Account
- Git

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file from `.env.example`:
```bash
cp .env.example .env
```

4. Update `.env` with your credentials:
```
DATABASE_URL=postgresql://user:password@localhost:5432/music_streaming
SPOTIFY_CLIENT_ID=your_spotify_client_id
SPOTIFY_CLIENT_SECRET=your_spotify_client_secret
JWT_SECRET=your_jwt_secret
PORT=5000
```

5. Set up database:
```bash
psql -U postgres -f database/schema.sql
```

6. Start the server:
```bash
npm run dev
```

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Update API endpoint in `src/config.js`:
```javascript
API_URL=http://localhost:5000
```

4. Start Expo:
```bash
expo start
```

5. Run on iOS or Android:
- Press `i` for iOS
- Press `a` for Android

## API Endpoints

### Authentication
- `POST /api/auth/login` - Spotify OAuth login
- `POST /api/auth/callback` - Spotify callback
- `POST /api/auth/logout` - Logout

### Music
- `GET /api/music/search?q=query` - Search music
- `GET /api/music/recommendations` - Get recommendations
- `GET /api/music/playlist/:id` - Get playlist details
- `POST /api/music/playlist` - Create playlist
- `POST /api/music/favorite/:trackId` - Add to favorites

### User
- `GET /api/user/profile` - Get user profile
- `GET /api/user/playlists` - Get user playlists
- `GET /api/user/favorites` - Get liked songs

## Environment Variables

See `.env.example` for all required environment variables.

## Spotify API Setup

1. Visit [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
2. Create a new application
3. Accept the terms and create the app
4. Copy `Client ID` and `Client Secret`
5. Set Redirect URI to: `http://localhost:5000/api/auth/callback`
6. Add these to your `.env` file

## Database Schema

The application uses PostgreSQL with the following main tables:
- `users` - User accounts
- `playlists` - User playlists
- `playlist_tracks` - Playlist contents
- `favorites` - Liked songs
- `sessions` - User sessions

See `database/schema.sql` for full schema.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see LICENSE file for details

## Support

For issues, questions, or suggestions, please open an issue on GitHub.

## Roadmap

- [ ] Offline mode
- [ ] Social features (follow users, share)
- [ ] Advanced search filters
- [ ] Lyrics display
- [ ] Podcast support
- [ ] AI-powered playlists
- [ ] Multi-language support
