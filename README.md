# 🚀 BriefReady

### 💡 Turn unclear client requests into clear project plans.

BriefReady is an intelligent client request analysis and project brief generator designed to help freelancers and developers understand project requirements before starting work.

It identifies confirmed requirements, highlights vague wording, detects missing information, and helps transform incomplete client requests into structured project briefs.

## 🎯 The Problem

Client requests are often incomplete or unclear. Phrases such as *"Build a modern website quickly"* can leave important questions unanswered about pages, features, deadlines, budget, and deliverables.

BriefReady aims to reduce this confusion by organizing the available information and highlighting what needs clarification.

## ✨ Key Features

- ✅ **Confirmed Requirements** – Identifies details explicitly mentioned in the client's request.
- 🔍 **Unclear Requirements** – Highlights vague or ambiguous words and phrases.
- 📌 **Missing Information** – Identifies important details that haven't been specified.
- ⚠️ **Scope Risk Detection** – Flags wording that could lead to uncontrolled project scope.
- 💬 **Original Text References** – Uses quoted text to trace findings back to the request.
- 📝 **Draft Project Brief** – Generates an editable project brief.
- 📋 **Deliverables Checklist** – Helps organize expected project deliverables.
- ❓ **Client Questions** – Suggests questions to clarify requirements.
- 🔄 **Keyword-Based Fallback** – Provides basic analysis when AI analysis is unavailable.
- 📋 **Copy and Edit** – Allows users to edit and copy generated content.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| 🎨 Frontend | HTML, CSS, JavaScript |
| ⚙️ Backend | Python |
| 🔧 Backend Framework | Flask |
| 🤖 AI Integration | Google Gemini API |
| 📦 Dependencies | Flask, google-genai, Gunicorn |

## 🔄 How It Works

1. 📝 The user pastes a client's project request.
2. 🔍 The frontend performs keyword-based analysis.
3. 🤖 If AI analysis is configured and available, the backend processes the request using the AI service.
4. 📊 Requirements are categorized as Confirmed, Unclear, or Missing.
5. 📋 The application generates a draft brief, deliverables checklist, and clarification questions.
6. ✏️ Users can edit and copy the generated content.

## 📁 Project Structure

```text
BriefReady/
│
├── app.py
├── index.html
├── requirements.txt
└── .gitignore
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

For AI-powered analysis, the backend expects a `GEMINI_API_KEY` environment variable. Configure it securely on the server. Never upload API keys to a public repository.

If AI analysis is unavailable, the frontend provides keyword-based fallback analysis.

## 🔒 Privacy Note

Avoid pasting confidential client information into the application. When AI analysis is enabled, submitted text is sent to the configured AI service for processing. Review the service's privacy terms before using it with sensitive information.

## 🚀 Future Improvements

- 🎯 Improve requirement classification accuracy.
- 🧠 Enhance handling of complex client requests.
- 🛡️ Improve validation of AI-generated results.
- 🧪 Add more robust error handling and testing.

## 🔗 Repository

[GitHub – BriefReady](https://github.com/niru-prog/BriefReady)

---

### 🌟 BriefReady
**Turn unclear requests into clearer project plans.**