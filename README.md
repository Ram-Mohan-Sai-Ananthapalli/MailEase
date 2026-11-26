# 📧 MailEase – Smart Email Generator

**MailEase** is an AI-powered web application that helps users generate professional emails quickly and easily. Users can enter their requirements, select a recipient type, and choose their preferred tone to generate well-structured emails using the Groq API.

## 🚀 Live Demo

[Add Your verbal Deployment Link Here](https://mailease.onrender.com/#home)

## ✨ Features

- **AI-Powered Email Generation:** Generate professional emails based on user requirements.
- **Recipient Selection:** Customize emails according to the recipient, such as HR, Manager, Client, or Friend.
- **Multiple Email Tones:** Choose from Professional, Formal, Friendly, Casual, and other tones.
- **Automatic Subject Generation:** Generate relevant email subject lines.
- **Structured Email Content:** Automatically generates greetings, email body, and closing messages.
- **User-Friendly Interface:** Simple and responsive interface for easy email creation.
- **Fast AI Responses:** Uses the Groq API for generating email content.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| HTML | Page structure |
| CSS | Styling and layout |
| JavaScript | Frontend interactions |
| Groq API | AI-powered email generation |
| python-dotenv | Environment variable management |
| Gunicorn | Production WSGI server |
| Render | Cloud deployment |

## 📂 Project Structure

```text
MailEase/
│
├── app.py
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
│
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

*Note: Update this structure if your actual project folders or filenames are different.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/MailEase.git
```

### 2. Navigate to the Project Directory

```bash
cd MailEase
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Mac/Linux:**
```bash
source venv/bin/activate
```

**Windows:**
```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace `your_groq_api_key` with your actual Groq API key.

**Important:** Never upload your API key or `.env` file to GitHub.

### 6. Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## 🔄 How It Works

1. User opens the MailEase web application.
2. Enters the email requirements or purpose.
3. Selects the recipient type.
4. Chooses the preferred email tone.
5. Clicks the Generate Email button.
6. Flask validates the input and processes the request.
7. The Groq API generates the email content.
8. The generated email, including subject, greeting, body, and closing, is displayed to the user.

## 🌐 Deployment

The application is deployed on **Render** using **Gunicorn** as the production WSGI server.

Example Gunicorn start command:

```bash
gunicorn app:app
```

Configure the `GROQ_API_KEY` environment variable in Render's environment settings.

## 🔐 Security

- API keys are managed through environment variables.
- Sensitive credentials are excluded from version control.
- `.env` should be included in `.gitignore`.

## 🎯 Future Enhancements

- Email templates for different professional situations.
- Copy-to-clipboard functionality.
- Support for multiple languages.
- Email history and saved drafts.
- Gmail integration for sending generated emails.

## 👨‍💻 Author

**Ram Mohan Sai**


⭐ If you find MailEase useful, consider giving this repository a star!
