# financial-tracking-app

The "Smart Spender" Crew Architecture
1. The OCR Specialist (The "Vision" Agent)
Tool: PaddleOCR (best for tables) or Surya OCR (great for currency symbols).
Role: Extracts raw text from uploaded images or PDFs.  
Goal: Turn an image of a Starbucks receipt into a text string: "Starbucks - $5.75 - 2026-05-05".

2. The Financial Categorizer (The "Brain" Agent)
Role: Takes the raw text and maps it to your budget categories.
Goal: Recognize that "Starbucks" is Food & Dining, while "Shell" is Transportation. It also formats the date and currency consistently.

3. The Data Architect (The "Database" Agent)
Role: Takes the structured data and appends it to a CSV or SQL database.
Goal: Ensures there are no duplicate entries and prepares the final data structure that your dashboard will read.

Component,Technology
Orchestration,CrewAI (manages the agents & tasks)
OCR Tool,PaddleOCR or EasyOCR (Python libraries)
Dashboard,"Streamlit (simple, fast Python web framework)"
Data Storage,Pandas (CSV) or SQLite

How the Dashboard Workflow Looks
Upload: You drop a photo of a receipt into the Streamlit file uploader.
Process: Streamlit triggers the CrewAI agents.
Validate: The dashboard shows you what the agents "read" and asks for a quick confirmation (Human-in-the-loop).
Visualize: Once confirmed, your charts (Pie charts for spending, Bar charts for monthly trends) update instantly.

