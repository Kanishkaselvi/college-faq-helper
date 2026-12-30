
# College FAQ Helper – Design

## 1. Application Flow

1. Student enters a college-related question.
2. Flask server receives the question.
3. Server checks whether the question is empty or too long.
4. FAQ search finds the most relevant information.
5. If no FAQ is found, display the fallback message.
6. If FAQ is found, AI generates an answer using only that FAQ information.
7. If AI fails, display the original FAQ information.
8. Display the answer and its source to the student.

## 2. Project Files

| File | Purpose |
|---|---|
| app.py | Handles Flask routes |
| service.py | Decides how to answer |
| faq.py | Searches FAQ information |
| ai.py | Connects to the AI model |
| data/faq.md | Stores approved FAQ information |
| templates/index.html | Displays the website |
| static/style.css | Handles website design |
| tests/ | Contains test cases |

## 3. Web Routes

| Route | Method | Purpose |
|---|---|---|
| / | GET, POST | Displays the website and accepts questions |
| /api/ask | POST | Returns an answer in JSON format |
| /health | GET | Checks whether the application is running |

## 4. Design Decisions

- Python and Flask are used to build the application.
- Word matching is used for searching small FAQ data.
- AI answers only from approved FAQ information.
- If AI is unavailable, the original FAQ answer is displayed.
- Unknown questions show the approved fallback message.
- No database is used in this initial design.

## 5. Approval

Approved by: Shanmugapriya M

Date: 30-12-2026

## 6. Failure Handling

- If no FAQ is found, show the fallback message.
- If the AI API fails, show the original FAQ answer.
- If the question is empty, ask the student to enter a question.
- Never generate answers using unapproved college information.

## 7. Technology Decision

- Backend: Python + Flask
- Frontend: HTML, CSS and JavaScript
- FAQ Search: Python word matching
- AI Integration: Gemini API
- Storage: Markdown FAQ file
- Build Route: Continue with the existing Flask project.