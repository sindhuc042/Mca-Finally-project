# DoubtHub – Academic Doubt Solving Platform

A full-stack web application for students to post, browse, and solve academic doubts.

## 📁 Project Structure

```
doubthub/
├── app.py                  # Flask application factory
├── config.py               # Configuration (DB, mail, uploads)
├── extensions.py           # Flask extensions (PyMongo, Mail, Bcrypt)
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variables template
├── routes/
│   ├── auth.py             # Register, login, logout
│   ├── doubts.py           # Post, view, edit, delete doubts
│   ├── comments.py         # Comments, replies, voting
│   ├── quiz.py             # Quiz list, take quiz, results
│   └── profile.py          # User profile & edit
├── templates/
│   ├── base.html           # Base layout with navbar
│   ├── home.html           # Homepage with search & filter
│   ├── login.html          # Login page
│   ├── register.html       # Registration page
│   ├── post_doubt.html     # Post / edit doubt form
│   ├── doubt_detail.html   # Doubt + comments + replies
│   ├── quiz_list.html      # All quizzes
│   ├── quiz.html           # Take a quiz
│   ├── quiz_result.html    # Quiz score & review
│   └── profile.html        # User profile & history
└── static/
    ├── css/style.css        # Full responsive stylesheet
    ├── js/main.js           # Flash auto-dismiss, helpers
    └── uploads/             # User-uploaded files (auto-created)
```

## ✨ Features

- **Authentication** – Register, login, logout with bcrypt-encrypted passwords
- **Session Management** – Persistent sessions, 7-day expiry
- **Doubt Posting** – Title, description, subject/category + file attachment
- **File Uploads** – Images (PNG/JPG/GIF) and PDF support
- **Search & Filter** – Search by keyword, filter by subject category
- **Comments & Replies** – Threaded comments with reply support
- **Voting System** – Upvote comments (one vote per user, toggleable)
- **Quiz Module** – 4 subject quizzes with MCQs, scoring, and history
- **Email Notifications** – Notify doubt owner on new replies via SMTP
- **User Profile** – View doubts, quiz history, edit name/bio/password
- **Responsive Design** – Works on mobile, tablet, and desktop

## 🛠 Tech Stack

| Layer      | Technology              |
|------------|-------------------------|
| Frontend   | HTML5, CSS3, Vanilla JS |
| Backend    | Python 3.10+, Flask 3   |
| Database   | MongoDB via PyMongo     |
| Auth       | Flask-Bcrypt + sessions |
| Email      | Flask-Mail (SMTP)       |
| Uploads    | Werkzeug file handling  |

## MongoDB Collections

| Collection   | Purpose                        |
|--------------|--------------------------------|
| users        | User accounts                  |
| doubts       | Academic questions             |
| comments     | Comments on doubts             |
| replies      | Replies to comments            |
| votes        | Upvotes (comment votes)        |
| quizzes      | Quiz definitions               |
| quiz_results | User quiz attempt history      |

## 🚀 Setup & Run

### Prerequisites
- Python 3.10 or higher
- MongoDB running locally (`mongod`) or a MongoDB Atlas URI
- pip

### 1. Clone / Download the project

```bash
cd doubthub
```

### 2. Create a virtual environment

```bash
python -m venv venv

# Activate:
# Windows:
venv\Scripts\activate

# macOS/Linux:
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set environment variables

```bash
cp .env.example .env
# Edit .env with your values
```

Key variables in `.env`:

```env
SECRET_KEY=your-secret-key
MONGO_URI=mongodb://localhost:27017/doubthub

# For email notifications (Gmail):
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your@gmail.com
MAIL_PASSWORD=your-app-password   # Use Gmail App Password
```

> **Gmail App Password:** Go to Google Account → Security → 2-Step Verification → App passwords → create one for "Mail".

### 5. Start MongoDB

```bash
# Local MongoDB
mongod

# OR use MongoDB Atlas — just set MONGO_URI to your Atlas connection string
```

### 6. Run the application

```bash
python app.py
```

Open your browser at: **http://localhost:5000**

---

## 🎯 How to Use

1. **Register** – Create an account at `/register`
2. **Post a Doubt** – Click "Post Doubt" in the navbar
3. **Browse** – Home page shows all doubts; use search/filter
4. **Comment** – Open any doubt and add comments
5. **Reply** – Click "Reply" on any comment
6. **Vote** – Click 👍 to upvote helpful comments
7. **Quiz** – Go to Quiz tab, take a subject MCQ quiz
8. **Profile** – View your doubts, quiz scores, and edit your info

## 🔧 Customization

- **Add subjects** – Edit `SUBJECTS` list in `routes/doubts.py`
- **Add quizzes** – Edit `SAMPLE_QUIZZES` in `routes/quiz.py`
- **Change colors** – Edit CSS variables in `static/css/style.css`
- **Email template** – Edit the HTML in `routes/comments.py → notify_doubt_owner()`

## ⚠️ Production Notes

- Set `DEBUG=False` in production
- Use a strong `SECRET_KEY`
- Store uploads on cloud storage (S3, Cloudinary) for scalability
- Use a production WSGI server like Gunicorn:
  ```bash
  gunicorn -w 4 app:app
  ```
# Mca-Finally-project
