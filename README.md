# ai-attendance-project-app

# SnapClass - AI Attendance System

An AI-powered attendance tracking app that automates student attendance using facial recognition on classroom photos.

## Features
- 📸 Capture classroom photos via camera or bulk upload
- 🤖 AI-based facial recognition to detect and identify students
- 🎙️ Voice-based attendance as an alternative to facial recognition
- ✅ Teacher can review and confirm attendance before saving
- ⬇️ Export attendance records as CSV file
- 🔗 Student quick enrollment via shareable join code link
- 📊 Attendance records dashboard for teachers
- 🗄️ Real-time database sync with Supabase

## Tech Stack
- **Frontend:** Streamlit
- **Database:** Supabase (PostgreSQL)
- **AI/ML:** Facial Recognition, Voice Recognition
- **Language:** Python

## Project Structure
```
├── app.py                         # Main entry point
├── src/
│   ├── screens/                   # UI screens
│   │   ├── home_screen.py
│   │   ├── teacher_screen.py
│   │   └── student_screen.py
│   ├── components/                # Reusable UI components
│   ├── pipelines/                 # AI pipelines (face + voice)
│   ├── database/                  # Supabase config and queries
│   └── ui/                        # Layout and styling
└── .streamlit/
    └── secrets.toml               # API credentials (not pushed to GitHub)
```

## Setup Instructions

### 1. Clone the repo
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up Supabase
- Create a project at [supabase.com](https://supabase.com)
- Create the following tables: `teachers`, `students`, `subjects`, `subject_students`, `attendance_logs`
- Copy your Project URL and anon key

### 4. Add credentials
Create a `.streamlit/secrets.toml` file:
```toml
SUPABASE_URL = "your-supabase-url"
SUPABASE_KEY = "your-supabase-anon-key"
```

### 5. Run the app
```bash
streamlit run app.py
```

## Screenshots
![Home Screen](assets/screenshot.png)

## License
This project is open source and available under the [MIT License](LICENSE).