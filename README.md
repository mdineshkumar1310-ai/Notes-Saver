# Notes Saver


## 🚀 Live Demo

**Try the application here:** [Notes Saver](https://notes-saver-2jws.onrender.com)



A lightweight, full-stack note-taking web application built with **Python, Flask, SQLite, HTML, CSS, and JavaScript**. Create, save, search, and manage personal notes through a clean, responsive interface.

## Overview

Notes Saver provides a simple way to capture ideas, organize personal notes, and access saved content after refreshing the page. It uses a Flask backend to handle requests and SQLite for persistent local storage.

## Features

- **Create and save notes** — Store notes through the web interface.
- **Persistent storage** — Retain saved notes in an SQLite database.
- **Live search** — Find notes by matching their content.
- **Responsive interface** — Use the application on desktop and mobile screens.
- **Dark mode** — Switch between light and dark themes.
- **Character counter** — Track note length up to 5,000 characters.
- **User feedback** — Display success and error messages during operations.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, Flask |
| Database | SQLite |
| Development tools | Visual Studio Code, Git, GitHub |

## Project Structure

```text
notes-saver/
├── app.py
├── static/
│   ├── script.js
│   └── style.css
├── templates/
│   └── index.html
├── .gitignore
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or a compatible version
- Git
- A modern web browser

### 1. Clone the repository

```bash
git clone https://github.com/mdineshkumar1310-ai/Notes-Saver.git
cd Notes-Saver
```

### 2. Create a virtual environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

If `requirements.txt` is present:

```bash
pip install -r requirements.txt
```

If it is not present yet, install Flask:

```bash
pip install Flask
```

Then create `requirements.txt` with your project's actual dependencies. For a Flask-only application, it can contain:

```text
Flask
```

### 4. Run the application

```bash
python app.py
```

Open the local URL shown in the terminal, typically:

```text
http://127.0.0.1:5000
```

## How It Works

1. The user enters a note in the browser.
2. JavaScript sends the note to the Flask backend using an HTTP request.
3. Flask processes the request and stores the note in SQLite.
4. The frontend retrieves the saved notes and renders them in the interface.
5. Search filters the displayed notes, while the database preserves saved content between page reloads.

## Testing

The following checks can be performed locally:

- Save a new note and verify that it appears in the list.
- Refresh the page and verify that the note remains.
- Search for an existing note.
- Test empty-note validation and error handling.
- Switch between light and dark themes.
- Verify that the SQLite database is updated.

## Future Improvements

- Edit existing notes
- Add note categories and tags
- Sort notes by creation date
- Add user authentication
- Deploy the application to a public hosting platform

## Author

**Dinesh Kumar**

Computer Science and Engineering Student


[GitHub Profile](https://github.com/mdineshkumar1310-ai)

## License

This project is intended for educational and portfolio purposes. Add a license file if you choose to distribute it under specific reuse terms.
