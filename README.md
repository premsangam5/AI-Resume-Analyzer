# AI Resume Analyzer

An LLM-powered Resume Analyzer that uses **Google Gemini AI** to evaluate resumes against job descriptions and provide actionable feedback.

🔗 **Live Demo:** https://ai-resume-analyzer-c64arjt8rc8wf5nhxgnbuf.streamlit.app/

## About the Project

AI Resume Analyzer is a Python-based web application built with Streamlit and Google's Gemini API.

Users can upload a PDF resume and paste a job description. The application uses an LLM to analyze the candidate's profile, evaluate job compatibility, identify skill gaps, and generate personalized recommendations.

Unlike basic keyword-matching systems, it uses AI to understand resume and job-description context.

## Features

- **PDF Resume Upload:** Extract text from uploaded PDF resumes.
- **Contact Extraction:** Identify candidate email addresses and phone numbers.
- **AI-Powered Analysis:** Use Google Gemini to evaluate resumes against job descriptions.
- **Resume Match Score:** Generate an estimated compatibility score.
- **Skills Analysis:** Identify matching and missing skills.
- **Strengths & Weaknesses:** Evaluate the candidate's profile.
- **Project & Experience Analysis:** Review relevant experience and projects.
- **Improvement Suggestions:** Generate actionable resume improvement recommendations.
- **Bullet Point Rewriting:** Suggest improved resume bullet points.
- **Learning Roadmap:** Recommend areas for skill development.
- **Downloadable Report:** Export the analysis as a JSON report.

## Screenshots

### Resume Upload
![Resume Upload](screenshots/upload.png)

### Skills Analysis
![Skills Analysis](screenshots/skills%20analysis.png)

### AI Analysis Dashboard
![Analysed Dashboard](screenshots/analysed%20dashboard.png)

### Resume Strength Check
![Resume Strength](screenshots/check%20strength.png)

### Analysis Report
![Analysis Report](screenshots/report.png)

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Streamlit | Web application interface |
| Google Gemini API | LLM-powered resume analysis |
| PyMuPDF | PDF text extraction |
| Regular Expressions | Contact information extraction |
| python-dotenv | Environment variable management |
| JSON | Structured AI analysis and report generation |
| Git & GitHub | Version control |

## How It Works

1. User uploads a PDF resume.
2. The application extracts text using PyMuPDF.
3. User provides a job description.
4. Extracted resume content and job description are sent to Google Gemini.
5. Gemini generates a structured analysis.
6. Streamlit displays the results and recommendations.
7. User can download the analysis report.

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/premsangam5/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_google_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
```

Replace the API key placeholder with your own Google AI Studio API key.

**Never commit your `.env` file or expose your API key publicly.**

### 4. Start the application

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal.

## Future Improvements

- Support for DOCX resumes.
- Advanced semantic matching and evaluation.
- Resume section-wise scoring.
- More detailed candidate benchmarking.
- Additional LLM providers.
- Automated resume optimization.

## Author

**Prem Sangam**

- GitHub: https://github.com/premsangam5
- LinkedIn: https://www.linkedin.com/in/prem-sangam/

---

*Built with Python, Streamlit and Google Gemini AI.*