ThinkWell AI – Mental Health Support Application

Overview

ThinkWell AI is an intelligent mental health support application designed to provide personalized therapeutic assistance using Cognitive Behavioral Therapy (CBT) techniques. The platform enables users to interact with an AI-powered therapist through a conversational interface, offering real-time support in a secure and user-friendly environment.

The application combines a FastAPI backend, machine learning models, and a Streamlit-based frontend to deliver engaging, session-based mental health interactions while maintaining strong privacy and data security standards.

Features

AI-Powered Therapy Sessions: Personalized CBT-based conversations with an AI therapist named ThinkWell.

Real-Time Chat Interaction: Dynamic and natural conversations powered by advanced language models.

Session Management: Users can start, continue, and end therapy sessions with conversation history preserved.

Secure User Authentication: Google OAuth integration for safe and authorized access.

Conversation Logging: Secure storage of session transcripts for continuity of care.

Responsive Interface: Accessible and optimized for different screen sizes and devices.

Technologies Used

Backend: FastAPI

Frontend: Streamlit

Database: MongoDB Atlas

AI & ML Services: Cohere Chatbot, RagChain

Authentication: Google OAuth

Serverless Hosting: Modal

Programming Language: Python

System Requirements

Python 3.8 or higher

Active internet connection

Google OAuth credentials

MongoDB Atlas account

Installation & Setup
1. Clone the repository
git clone https://github.com/yourusername/ThinkWell-AI.git
cd ThinkWell-AI

2. Install dependencies
pip install -r requirements.txt

3. Configure Environment Variables

Set up Google OAuth credentials

Configure MongoDB Atlas connection

Add required API keys and secrets in the application configuration

4. Run the Backend Server
modal serve modal_back.py

5. Run the Frontend Application
streamlit run streamlit_app.py

6. Access the Application

Open your browser and navigate to the provided localhost URL to start interacting with ThinkWell AI.

Usage

Log in using a Google account.

Start a therapy session with the AI chatbot.

Engage in real-time CBT-based conversations.

End sessions securely with data stored for future continuity.

Security & Privacy

All user interactions are handled with strict confidentiality.

Authentication is secured using Google OAuth.

Session data and transcripts are stored securely in MongoDB Atlas with controlled access.

Contributing

Contributions are welcome to improve this project.

Fork the repository

Create a feature branch:

git checkout -b feature-branch


Commit your changes:

git commit -m "Add new feature"


Push to GitHub:

git push origin feature-branch


Open a pull request

License

This project is licensed under the MIT License.
See the LICENSE file for more details.

Contact

For questions, suggestions, or collaboration:

Email: malithhanchapola.dev@gmail.com

GitHub: https://github.com/yourusername
