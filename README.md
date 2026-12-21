# CyberAware

CyberAware is a web-based cybersecurity awareness learning and assessment app. Users can study common online safety topics, take quizzes, track their progress, and earn a certificate.

## Features

- Account registration, login, profile management, and password reset
- English and Bahasa Melayu interface and quiz content
- Five learning topics, each with a lesson video and a five-question quiz
- Topic progression: score at least 4 out of 5 to unlock the next topic
- Quiz results and answer reviews
- AI-generated personalized practice questions using Google Gemini
- Completion certificate, printable or savable as a PDF
- SQLite storage for accounts, quiz attempts, and progress
- Admin content management for lesson videos and bilingual quiz questions
- Admin audit log for video and question changes

Topics include cyberbullying, online grooming, phishing, identity theft, and malware and malicious downloads.

## Technology

- Python and Flask
- SQLite
- Jinja templates
- Google Gemini API for personalized practice questions
- Tailwind CSS via CDN

## Requirements

- Python 3
- pip
- A Google Gemini API key for personalized practice questions

## Run locally

From the project directory, create and activate a virtual environment, then install the dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Create a `.env` file in the project directory for any settings you need (see [Configuration](#configuration)). Start the app:

```powershell
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser. The app initializes its SQLite database and loads the question bank when it starts.

## Configuration

The app loads environment variables from `.env` when available.

| Variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Enables AI-generated personalized practice questions. |
| `GEMINI_MODEL` | Gemini model name; defaults to `gemini-3.5-flash-lite`. |
| `SECRET_KEY` | Flask session signing key. Required in production; in development, a temporary key is generated if unset. |
| `APP_ENV` | Set to `production` for production configuration. |
| `PUBLIC_BASE_URL` | Public app URL. Production must use HTTPS. Defaults to `http://127.0.0.1:5000`. |
| `MAIL_SERVER` | SMTP server used to send password-reset emails. |
| `MAIL_PORT` | SMTP port. The app connects using STARTTLS. |
| `MAIL_USERNAME` | SMTP username. |
| `MAIL_PASSWORD` | SMTP password. |
| `MAIL_DEFAULT_SENDER` | Sender address for password-reset emails. |

Example `.env` for local development:

```dotenv
GEMINI_API_KEY=your-gemini-api-key
SECRET_KEY=replace-with-a-long-random-secret
```

Email settings are needed for password-reset emails. Keep `.env` and all credentials private; do not commit them to version control.

## Project structure

```text
.
├── app.py                 # Flask application and routes
├── cyberaware.db          # SQLite database
├── questions.json         # English quiz question bank
├── questions_ms.json      # Bahasa Melayu quiz content
├── translations.py        # Interface translations
├── requirements.txt       # Python dependencies
└── templates/
    ├── admin.html         # Admin content dashboard
    ├── admin_question.html # Bilingual question editor
    └── ...                # Other application pages
```

## Progress and certificates

Pass each topic with at least 4 correct answers out of 5 to unlock the next one. After passing all five topics, complete the five-question **Improve My Skill** practice round with all five answers correct to qualify for a certificate.

The database stores account and learning records locally in `cyberaware.db`. Keep this file if you want to preserve existing accounts and progress.

## Admin content management

The admin area manages lesson video links and bilingual quiz questions for the existing topics. It does not add or remove topics, so the five-topic learning progression and certificate requirements remain unchanged.

Create the first admin account from a trusted terminal in the project directory:

```powershell
python app.py create-admin
```

The reserved administrator email is `cyberawarefyp@gmail.com`.

- If this email already belongs to a regular account, the setup command asks for that account's current password before promoting it.
- If no account exists, the command asks for an admin username, full name, and password.
- Password input is hidden, and the password is stored as a secure hash.
- The setup command can create only the first administrator and refuses to run once an admin account exists.

After setup, sign in with the administrator account and choose **Admin** from the menu.

The admin dashboard allows the administrator to:

- Update the YouTube embed URL used for each topic's learning video.
- Edit every existing question's English and Bahasa Melayu prompt.
- Edit all four options and each answer's explanation in both languages.
- Change the correct answer.
- Review the latest 20 admin changes recorded in the database.

Admin routes require administrator authentication, and video URLs must be valid YouTube embed links. Content changes do not alter the topic structure or rewrite the saved answer reviews of completed quiz attempts.

The database is the active content source after initial setup; changing the JSON seed files will not overwrite content edited through the admin area.
