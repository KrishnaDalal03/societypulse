# SocietyPulse

SocietyPulse is a mobile-responsive resident issue reporting and incident command console that groups related apartment complaints into master incidents and gives society admins tools to resolve, reply, and manage wings and residents.

## Live Demo
- **Live App:** https://societypulse.onrender.com
- **Admin Demo Passcode:** `admin123`

## AI Tools, Models & Libraries Used
- **AI Tools & Assistants:** Google AI Studio (UI prototyping and design system), Gemini (code refactoring, frontend integration, and deployment workflows)
- **Models:** Configured LLM triage model used by the backend pipeline (with rule-based fallback when API keys are not active)
- **Backend & Frontend Libraries:** Python 3, Flask, Gunicorn, HTML5/CSS3/Vanilla JavaScript, DM Sans & DM Mono (Google Fonts), Material Symbols Outlined

## Local Installation & Setup
1. Clone the repository and enter the folder:
   ```bash
   git clone [https://github.com/krkrishna/societypulse.git](https://github.com/krkrishna/societypulse.git)
   cd societypulse
   ```
2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Run the application locally:
   ```bash
   python app.py
   ```
4. Open `[http://127.0.0.1:5000](http://127.0.0.1:5000)` in your browser.

## Quick Demo Walkthrough
1. Click **Admin Login** (top right), enter `admin123`, and click **Reset Demo**.
2. Click **Triage Message**, select **Wing**, **Floor**, and **Resident Name**, choose an issue type, and submit a report.
3. Submit a second report for the same wing and issue to see tickets cluster into a **Master Incident**.
4. Open the Master Incident as Admin to post a reply, update vendor status, or mark it **Resolved**.
