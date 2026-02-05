# 🐼 Sarcastic Panda's "I'll Do It Later" Cold Email Generator

Look, we all know you're too lazy to write another personalized cold email. That's why I, the Sarcastic Panda, built this. It uses "AI" (basically a spicy autocomplete) to scrape jobs and generate emails so you can go back to eating bamboo or whatever it is humans do when they aren't pretending to be productive.

This project leverages Groq-powered LLMs, Langchain, and a bunch of other stuff I barely understand to automate the soul-crushing process of job applications.

## 🙄 Features (If you can call them that)

- **Web Scraping:** It actually tries to extract job postings from web pages. Sometimes it even works!
- **Job Extraction:** Turns messy web text into clean JSON. Because machines are better at organizing things than you are.
- **Personalized Emails:** Generates emails that sound like you actually care about the job. (Spoiler: You don't).
- **Vector Database Integration:** Uses Chromadb to find your "skills" and match them with jobs. 
- **Dynamic Laziness:** The ultimate tool for the modern, unmotivated job seeker.

## 🛠️ Technologies I Had to Use

- **LLM Integration (Groq):** Using Llama-3.1-70B because it's smarter than both of us.
- **Langchain:** Chaining things together because coding is hard.
- **Flask:** The backend. It's simple, just like your career goals.
- **React.js:** The frontend. It looks better than your current resume.
- **Chromadb:** A vector database. Fancy, right?
- **Pandas:** Obviously. It's in the name.

## 🚀 Setup Instructions (If you must)

### Prerequisites
- Python 3 (Don't ask me which version, just pick a recent one).
- Node.js and npm (The black hole of your disk space).
- Groq API key (You need to actually sign up for something).

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/sarcasticpanda/cold_email.git
   cd cold_email
   ```

2. **Backend Setup (Flask):**
   - Create a virtual environment (Because your global python is a mess):
     ```bash
     python3 -m venv venv
     # On Windows:
     .\venv\Scripts\activate
     # On Mac/Linux:
     source venv/bin/activate
     ```
   - Install the dependencies (Wait for 5 minutes):
     ```bash
     pip install -r requirements.txt
     ```
   - Set up your API key (Don't leak it, genius):
     ```bash
     export GROQ_API_KEY="your-api-key"
     ```
   - Start the server:
     ```bash
     python app.py
     ```

3. **Frontend Setup (React):**
   - Go to the frontend folder:
     ```bash
     cd frontend
     ```
   - Install more stuff:
     ```bash
     npm install
     ```
   - Run the dev server:
     ```bash
     npm run dev
     ```

## 📉 Example Output

It gives you JSON. You know, that thing with the curly braces?

```json
{
  "subject": "I'm the Lead Software Engineer you're looking for, probably.",
  "body": "Dear Hiring Manager, I saw your job posting. Here is why I'm better than everyone else..."
}
```

## 🛌 Future Enhancements (Maybe, if I feel like it)

- **Automated Ghosting Detection:** So you know exactly when they've ignored you.
- **Sarcasm Detection:** To make sure the emails aren't *too* honest.
- **One-Click Resignation:** For when you finally get the job and realize you hate it.

## 📜 License

MIT License. Do whatever you want, I'm going for a nap.
