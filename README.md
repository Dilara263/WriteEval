# WriteEval – AI IELTS Writing Evaluator
 
A web tool for practising **IELTS Writing Task 1 and Task 2**. You write an essay against a 60-minute timer, and Google Gemini scores it on the four official IELTS criteria, marks your mistakes, suggests a stronger version and analyses your vocabulary.
 
**Tech:** Python · FastAPI · Google Gemini API · HTML/CSS · vanilla JavaScript (Fetch API) · Chart.js
 
## Features
 
| Feature | What it does |
|---|---|
| **Band score evaluation** (`POST /evaluate`) | Scores Task Achievement/Response, Coherence & Cohesion, Lexical Resource, and Grammatical Range & Accuracy (0–9), with an overall band and a short explanation for each. The frontend extracts the scores and draws them as a bar chart. |
| **Error highlighting** (`POST /correct`) | Returns the essay with every grammar, spelling and punctuation error highlighted (hover for the explanation), plus a fully corrected version. |
| **Improvement** (`POST /improve`) | Rewrites the essay at Band-9 level while keeping the original ideas. |
| **Text analysis** (`POST /analyze`) | Word count, number of mistakes, the five most repeated words and a CEFR vocabulary distribution (A1–C2). |
| **Exam timer** | 60-minute countdown, like the real exam. |
 
## How it works
 
- The prompts ask Gemini to answer in strict JSON. The backend strips any Markdown code fences and parses the result with `json.loads`. If parsing fails, it falls back to a safe default, so the UI never breaks.
- The Gemini SDK call is blocking, so it runs in a thread executor (`run_in_executor`) to keep the FastAPI endpoints async.
 
## Project structure
 
```
app/
  main.py       FastAPI app and the four endpoints (CORS enabled)
  model.py      Gemini prompts and response parsing
  schemas.py    request model (text, task_type)
frontend/
  index.html    UI
  style.css
static/
  app.js        API calls, timer, highlighting, Chart.js chart
```
 
## Running locally
 
```bash
git clone https://github.com/Dilara263/WriteEval.git
cd WriteEval
pip install -r requirements.txt
```
 
Create a `.env` file in the project root with your Gemini API key (from Google AI Studio):
 
```
GOOGLE_API_KEY=your_key_here
```
 
Start the backend:
 
```bash
uvicorn app.main:app --reload
```
 
Then open `frontend/index.html` in your browser. It calls the API at `http://127.0.0.1:8000`.
 
