# Top 10 Movies Website

A Flask-based web application for managing and rating your top 10 movies. Search for movies using The Movie Database (TMDB) API, add them to your collection, rate them, and write reviews.

## Features

- 🎬 **Search Movies** - Search for movies using TMDB API
- ⭐ **Rate & Review** - Add ratings (0-10) and write reviews for movies
- 📊 **Auto-Ranking** - Movies are automatically ranked by rating
- 🗑️ **Manage Collection** - Add, update, and delete movies from your collection
- 🎨 **Responsive UI** - Bootstrap-based responsive design
- 💾 **Persistent Storage** - SQLite database for storing your movie collection

## Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- TMDB API credentials (free account at https://www.themoviedb.org/settings/api)

## Installation

### 1. Clone or Navigate to Project Directory

```bash
cd /home/samandari/media/StarK/Programs/SetUps/Program/Projects/Python/100Days/Top10MoviesWebsite
```

### 2. Create a Virtual Environment (Recommended)

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On Linux/Mac:
source venv/bin/activate

# On Windows:
# venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables

Create a `.env` file in the project root directory:

```bash
cp .env.example .env
```

Edit `.env` and add your TMDB API credentials:

```
TMDB_API_KEY=your_actual_api_key_here
TMDB_ACCESS_TOKEN=your_actual_access_token_here
FLASK_SECRET_KEY=your_secret_key_here
```

**How to get TMDB credentials:**

1. Go to https://www.themoviedb.org/settings/api
2. Sign up for a free account if you don't have one
3. Request an API key
4. Copy your API Key and Access Token (Bearer Token) into the `.env` file

### 5. Run the Application

```bash
python main.py
```

The application will start on `http://localhost:5000`

## Usage

### Home Page

- View all your movies sorted by rating (highest first)
- See movie details including title, year, description, rating, and review

### Add a Movie

1. Click the "Add Movie" button
2. Enter the movie title
3. Select from search results
4. Add your rating (0-10) and review
5. Movie is added to your collection

### Edit a Movie

1. Click the "Edit" button on any movie
2. Update the rating and review
3. Click "Done" to save changes

### Delete a Movie

1. Click the "Delete" button on any movie
2. Movie is removed from your collection

## Project Structure

```
Top10MoviesWebsite/
├── main.py                 # Flask routes and application entry point
├── classes.py              # Database models and forms
├── crud.py                 # Utility functions (not actively used)
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variables template
├── .gitignore              # Git ignore rules
├── README.md               # This file
├── templates/              # HTML templates
│   ├── index.html          # Home page
│   ├── add.html            # Add movie form
│   ├── edit.html           # Edit movie form
│   └── select.html         # Movie selection from search results
├── static/                 # Static files
│   └── css/
│       └── styles.css      # Custom styles
└── instance/               # Instance folder (created at runtime)
    └── top10_movies.db     # SQLite database
```

## Database Schema

### Movie Table

| Column      | Type        | Description             |
| ----------- | ----------- | ----------------------- |
| id          | Integer     | Primary key             |
| title       | String(250) | Movie title (unique)    |
| year        | Integer     | Release year            |
| description | String(500) | Movie overview          |
| rating      | Float       | User rating (0-10)      |
| ranking     | Integer     | Auto-calculated ranking |
| review      | String(250) | User review             |
| status      | Enum        | Movie status (optional) |
| img_url     | String(250) | Movie poster URL        |

## Troubleshooting

### ModuleNotFoundError: No module named 'flask'

**Solution:** Make sure you've activated the virtual environment and installed dependencies:

```bash
source venv/bin/activate
pip install -r requirements.txt
```

### TMDB API Key Not Working

**Solution:**

- Verify your API key and access token are correct in `.env`
- Check that you're using the correct format (API Key vs Access Token)
- Ensure your TMDB account has API access enabled

### Database Locked Error

**Solution:**

- Close any other instances of the application
- Delete `instance/top10_movies.db` to reset the database
- Restart the application

### Port Already in Use

**Solution:** The app runs on port 5000 by default. If it's in use, modify `main.py`:

```python
if __name__ == '__main__':
    app.run(debug=True, port=5001)  # Use a different port
```

## Technologies Used

- **Flask** - Web framework
- **SQLAlchemy** - ORM for database
- **Flask-WTF** - Form handling
- **Flask-Bootstrap** - Bootstrap integration
- **SQLite** - Database
- **TMDB API** - Movie data source
- **Requests** - HTTP library

## Security Notes

- Never commit `.env` file to version control
- Keep your TMDB API credentials private
- The `FLASK_SECRET_KEY` is used for session management; change it in production
- Use environment variables for all sensitive data

## Development

### Running in Debug Mode

The application is configured to run in debug mode by default:

```bash
python main.py
```

Debug mode enables:

- Auto-reloading on code changes
- Interactive debugger
- Detailed error messages

### Deactivating Virtual Environment

When done working:

```bash
deactivate
```

## License

This project is part of the 100 Days of Code challenge.

## Support

For issues or questions:

1. Check the Troubleshooting section
2. Verify all dependencies are installed
3. Ensure TMDB API credentials are correct
4. Check that the database file has proper permissions

---

**Last Updated:** 2025
**Python Version:** 3.8+
**Flask Version:** 2.3.3
