# ThinkWell AI – Mental Health Support Application

## Overview

The **ThinkWell AI** is an intelligent mental health support application designed to provide **personalized therapeutic assistance** using **Cognitive Behavioral Therapy (CBT)** techniques. The platform allows users to interact with an AI-powered therapist through a conversational interface, offering real-time support in a secure and user-friendly environment.

The system integrates a **FastAPI backend**, advanced **machine learning models**, and a **Streamlit-based frontend** to deliver engaging, session-based mental health interactions while ensuring strong privacy and data security.

## Features

* **AI-Powered Therapy Sessions:** Personalized CBT-based conversations with an AI therapist named *ThinkWell*
* **Real-Time Chat Interaction:** Dynamic and natural conversations powered by advanced language models
* **Session Management:** Start, continue, and end therapy sessions with saved conversation history
* **Secure Authentication:** Google OAuth integration for safe and authorized access
* **Conversation Logging:** Secure storage of session transcripts for continuity
* **Responsive Interface:** Optimized for multiple devices and screen sizes

## Technologies Used

* **Backend:** FastAPI
* **Frontend:** Streamlit
* **Database:** MongoDB Atlas
* **AI & ML Services:** Cohere Chatbot, RagChain
* **Authentication:** Google OAuth
* **Serverless Hosting:** Modal
* **Programming Language:** Python

## System Requirements

* Python 3.8 or higher
* Active internet connection
* Google OAuth credentials
* MongoDB Atlas account

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/ThinkWell-AI.git
cd ThinkWell-AI
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

* Set up **Google OAuth credentials**
* Configure **MongoDB Atlas connection**
* Add required API keys and secrets

### 4. Run the backend server

```bash
modal serve modal_back.py
```

### 5. Run the frontend application

```bash
streamlit run streamlit_app.py
```

### 6. Access the application

Open your browser and navigate to the provided localhost URL to interact with ThinkWell AI.

## Usage

* Log in using a Google account
* Start a therapy session with the AI chatbot
* Engage in real-time CBT-based conversations
* End sessions securely with saved history

## Security & Privacy

* All user interactions are handled with strict confidentiality
* Authentication is secured using Google OAuth
* Session data is stored securely in MongoDB Atlas
* No unauthorized access to user data

## Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch:

   ```bash
   git checkout -b feature-branch
   ```
3. Commit your changes:

   ```bash
   git commit -m "Add new feature"
   ```
4. Push to GitHub:

   ```bash
   git push origin feature-branch
   ```
5. Open a pull request

## License

This project is licensed under the **MIT License**.
See the LICENSE file for details.

## Contact

For questions, suggestions, or collaboration:

* **Email:** [malithhanchapola.dev@gmail.com](mailto:malithhanchapola.dev@gmail.com)
* **GitHub:** [https://github.com/yourusername](https://github.com/yourusername)

