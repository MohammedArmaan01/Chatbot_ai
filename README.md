# Socxo Chatbot

A secure, AI-powered conversational assistant built with Flask and OpenAI.

 Features

*   AI Intelligence: Powered by OpenAI's `gpt-3.5-turbo` model for natural, context-aware conversations.
*   User Authentication: Secure signup and login system to protect user data.
*   Chat History: Automatically saves conversations and message history to the database.
*   Token Tracking: Monitors token usage per user/conversation to manage API costs (limit set to 20,000 tokens).
*   Responsive UI: Modern, clean interface built with Bootstrap 5 that works on desktop and mobile.
*   Session Management: Secure session handling with cookie protection.

 Tech Stack

*   Backend: Python, Flask, Flask-SQLAlchemy, Flask-Bcrypt
*   Database: MySQL (via PyMySQL)
*   Frontend: HTML5, CSS3, JavaScript (jQuery), Bootstrap 5
*   AI Integration: OpenAI API

 Setup

1.  Install Dependencies:
    ```bash
    pip install -r requirements.txt
    ```

2.  Configuration:
    Create a `.env` file in the root directory and add your keys:
    ```env
    SECRET_KEY=your_secret_key
    OPENAI_API_KEY=your_openai_api_key
    ```

3.  Run the Application:
    ```bash
    python app.py
    ```
    Access the app at `http://localhost:5000`.

 Security

*   Passwords are hashed using Bcrypt.
*   Session cookies are configured with `HttpOnly` and `SameSite` policies.
*   API keys are managed via environment variables.
