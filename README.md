# Query-Databases-with-AI
LangChain SQL Chatbot: Query Databases with AI 🚀 Interact with SQL databases using natural language! This open-source Streamlit app leverages LangChain and Groq Llama3 to enable conversational querying of SQLite, PostgreSQL, and MySQL databases.
Features
✅ Chat with your database using AI
✅ Supports SQLite, PostgreSQL, and MySQL
✅ Uses LangChain SQL Agent for intelligent query generation
✅ Secure API Key input for Groq Llama3 model
✅ Optimized for performance with caching

Installation

1. Clone the Repository
git clone https://github.com/ravirch/Query-Databases-with-AI.git
cd langchain-sql-chatbot

3. Create a Virtual Environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

5. Install Dependencies
pip install -r requirements.txt

7. Run the Streamlit App
streamlit run app.py

Configuration

Database Connection
SQLite: Uses student.db by default.

PostgreSQL: Enter host, user, password, and database name in the sidebar.
MySQL: Similar setup to PostgreSQL.

API Key
You need a Groq API Key to use the Llama3 model. Enter it in the sidebar.

Usage
Select a database from the sidebar.
Provide credentials (if using PostgreSQL/MySQL).
Enter your query in plain English (e.g., "Show top 10 students from student.db").
The chatbot generates and executes the SQL query.
View responses instantly in the chat interface.

Tech Stack

Streamlit → UI & Chatbot Interface
LangChain → SQL Agent for Query Processing
Groq Llama3 → AI-Powered Query Understanding
SQLAlchemy → Database Connection
SQLite, PostgreSQL, MySQL → Supported Databases

Contributing
🎯 Want to improve this project ?

Fork this repository
Create a new branch
Make your changes
Submit a pull request
All contributions are welcome!
