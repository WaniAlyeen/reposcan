# 🔬 RepoScan — AI Medical Scan Analysis

> AI-powered medical imaging assistant for patients in Kashmir Valley

RepoScan helps everyday people understand their X-rays, MRIs, and skin condition photos through plain-English AI analysis — and connects them directly to the right specialist in Kashmir.

## ✨ Features

- 🔍 **Instant scan analysis** — X-rays, MRIs, CT scans, skin photos
- 📋 **Clinical-grade reports** — structured, honest, detailed
- 🚨 **Urgency detection** — tells you what to do RIGHT NOW
- 👨‍⚕️ **Kashmir doctor directory** — 22 specialists, one tap away
- 📞 **Direct contact** — clickable phone numbers for each doctor
- 🔒 **100% private** — no data stored, no backend

## 🛠️ Tech Stack

- **Frontend:** React + Tailwind CSS
- **AI:** OpenRouter Vision API (free tier)
- **Routing:** React Router DOM
- **Built with:** Claude Code

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/WaniAlyeen/reposcan.git
cd reposcan
```

### 2. Install dependencies
```bash
npm install
```

### 3. Set up environment variables
```bash
cp .env.example .env
```
Add your OpenRouter API key to .env:
```
REACT_APP_OPENROUTER_API_KEY=your_key_here
```

### 4. Run the app
```bash
npm start
```

## 📁 Project Structure

```
reposcan/
├── public/
│   └── assets/
│       ├── logo.svg
│       └── Phone.png
├── src/
│   ├── components/
│   │   ├── Loader.jsx
│   │   ├── UploadScreen.jsx
│   │   ├── ContextForm.jsx
│   │   └── UrgencyBadge.jsx
│   ├── pages/
│   │   ├── LandingPage.jsx
│   │   └── AnalyzePage.jsx
│   ├── services/
│   │   └── gemini.js
│   └── App.jsx
└── README.md
```

## 💡 The Story Behind RepoScan

Last month, a doctor missed a critical finding on my mother's X-ray. By chance, a specialist in our family caught it — and she was put on emergency oxygen. That same X-ray, when uploaded to AI, caught the same finding instantly.

RepoScan was built so no family in Kashmir has to rely on luck.

## ⚠️ Disclaimer

RepoScan is not a substitute for professional medical advice. Always consult a qualified doctor before making health decisions.

---

*Built with ❤️ for Kashmir · MLH Hackathon 2026*
