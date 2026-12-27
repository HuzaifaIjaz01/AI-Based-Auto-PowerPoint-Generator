# 📊 AI-Based Auto PowerPoint Generator

An AI-powered application that automates the process of researching topics and generating PowerPoint presentations using Python.

The application provides a user-friendly web interface built with Streamlit, allowing users to enter a topic, collect online research, and generate downloadable PowerPoint presentations.

## 🚀 Features

- User-friendly graphical interface using Streamlit.
- Automatic topic research using Tavily API.
- Research results organization and JSON storage.
- Automatic PowerPoint generation.
- Multiple presentation theme options.
- Download generated PowerPoint files.
- Research preview through the web interface.

## 🛠️ Technologies Used

- **Python** – Core programming language.
- **Streamlit** – Graphical user interface.
- **Tavily API** – Online research and information retrieval.
- **python-pptx** – PowerPoint presentation generation.
- **Google Gemini API** – Planned AI-powered slide content generation.
- **JSON** – Research data storage.

## 📁 Project Structure

```text
AI_PowerPoint_Generator/
│
├── assets/
│
├── research/
│   └── research_data.json
│
├── generated_presentations/
│
├── venv/
│
├── app.py
├── ai_content.py
├── research.py
├── ppt_generator.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open Project Folder

```bash
cd AI_PowerPoint_Generator
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows PowerShell:**

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

## 🔑 API Configuration

Create a `.env` file in the project root directory.

Add your API keys:

```env
GEMINI_API_KEY=your_gemini_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Get API keys from:

- [Google AI Studio](https://aistudio.google.com/)
- [Tavily](https://tavily.com/)

**Important:** Never upload your actual API keys or `.env` file to GitHub.

## ▶️ Run the Application

Start the Streamlit application:

```bash
streamlit run app.py
```

Open the local URL displayed in the terminal, usually:

```text
http://localhost:8501
```

## 📌 How It Works

1. Enter a presentation topic.
2. Select the number of slides and presentation theme.
3. The application researches the topic using Tavily.
4. Research information is organized and stored in JSON format.
5. The PowerPoint generator creates presentation slides.
6. Download the generated `.pptx` file.

## 🔮 Future Improvements

- Fully integrated Google Gemini AI content generation.
- AI-generated slide titles and bullet points.
- More professional PowerPoint templates.
- Automatic images and graphics on slides.
- Custom fonts, colors, and layouts.
- PDF export functionality.
- Improved slide customization.

## 👨‍💻 Project Information

**Project Name:** AI-Based Auto PowerPoint Generator

**Project Type:** Python Internship Project

**Purpose:** To automate research and PowerPoint presentation creation using AI and Python technologies.

---

⭐ If you find this project interesting, consider giving it a star!
