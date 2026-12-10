# 🚀 BriefReady

### 💡 Turn unclear client requests into clear project plans.

BriefReady is a client request analysis and project brief generator designed to help freelancers and developers understand project requirements before starting work.

It identifies confirmed requirements, highlights vague wording, detects missing information, and transforms incomplete client requests into structured project briefs.

## 🎯 The Problem

Client requests are often incomplete or unclear. Phrases such as *"Build a modern website quickly"* can leave important questions unanswered about pages, features, deadlines, budget, and deliverables.

BriefReady aims to reduce this confusion by organizing available information and highlighting what needs clarification.

## ✨ Key Features

- ✅ **Confirmed Requirements** – Identifies details explicitly mentioned in the client's request.
- 🔍 **Unclear Requirements** – Highlights vague or ambiguous words and phrases.
- 📌 **Missing Information** – Identifies important details that haven't been specified.
- ⚠️ **Scope Risk Detection** – Flags wording that could lead to uncontrolled project scope.
- 💬 **Original Text References** – Helps trace findings back to the original request.
- 📝 **Draft Project Brief** – Generates an editable project brief.
- 📋 **Deliverables Checklist** – Organizes expected project deliverables.
- ❓ **Client Questions** – Suggests questions to clarify requirements.
- 🔄 **Keyword-Based Fallback** – Provides basic analysis when AI analysis is unavailable.
- 📋 **Copy and Edit** – Allows users to edit and copy generated content.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| 🎨 Frontend | HTML5 |
| 🎨 Styling | CSS3 (embedded in `index.html`) |
| ⚡ Client-side Logic | JavaScript (embedded in `index.html`) |
| ⚙️ Backend | Python |
| 🔧 Backend Framework | Flask |
| 🤖 AI Integration | Google Gemini API |
| 📦 Dependencies | Flask, google-genai, Gunicorn |

### 🏗️ Project Architecture

- **HTML5:** Structures the user interface.
- **CSS3:** Handles styling and visual presentation.
- **JavaScript:** Manages user interactions, keyword-based analysis, and displaying results.
- **Python + Flask:** Handles backend requests and provides the analysis API.
- **Google Gemini API:** Optional AI integration for analysing client requests when configured.

*Note: CSS and JavaScript are included within the `<style>` and `<script>` sections of `index.html`, rather than stored in separate files.*

## 🔄 How It Works

1. 📝 The user enters a client's project request.
2. 🔍 The frontend performs keyword-based analysis.
3. 🤖 If AI analysis is configured and available, the backend processes the request using Gemini.
4. 📊 Requirements are categorized as Confirmed, Unclear, or Missing.
5. 📋 The application generates a draft brief, deliverables checklist, and clarification questions.
6. ✏️ Users can edit and copy the generated content.

## 📁 Project Structure

```text
BriefReady/
│
├── app.py             # Python Flask backend
├── index.html         # HTML, embedded CSS and JavaScript
├── requirements.txt   # Python dependencies
├── .gitignore         # Excludes unnecessary and private files
└── README.md          # Project documentation
```

## 💻 Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/niru-prog/BriefReady.git
```

**2. Navigate to the project folder**

```bash
cd BriefReady
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Start the Flask application**

```bash
python app.py
```

**5. Open in your browser**

```text
http://127.0.0.1:5000
```

## 🤖 AI Configuration

The backend supports Google Gemini API integration.

For AI-powered analysis, the backend expects a `GEMINI_API_KEY` environment variable.

- Configure the API key securely as an environment variable.
- Never upload API keys or other secrets to a public repository.
- If AI analysis is unavailable, the application can use its keyword-based fallback.

**Current implementation note:** Gemini integration is present in the backend, but the tested version currently uses keyword-based analysis because an API key has not been configured.

## 🔒 Privacy Note

Avoid entering confidential client information. When AI analysis is enabled, submitted text is sent to the configured AI service for processing. Review the service's privacy terms before using it with sensitive information.

## 🚀 Future Improvements

- 🎯 Improve requirement classification accuracy.
- 🧠 Enhance handling of complex client requests.
- 🛡️ Improve validation of AI-generated results.
- 🧪 Expand testing and error handling.
- 🌐 Deploy the application for public access.

## 🔗 Source Code

[GitHub – BriefReady](https://github.com/niru-prog/BriefReady)

---

### 🌟 BriefReady

**Every unclear request deserves a clearer plan.**</