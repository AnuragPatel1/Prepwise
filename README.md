# PrepWise

**PrepWise** is an AI-powered platform to practice mock interviews and receive structured, meaningful feedback.  
Built with **Next.js 15**, **React 19**, **Tailwind CSS 4**, **Google’s Gemini (via ai SDK)**, and **Firebase**.  
The app secures sessions using Firebase Admin + cookies and stores interview history and feedback in Firestore.

---

## ✨ Features

- **AI-Generated Interview Questions** using Gemini
- **Voice-Based Interview Flow** with continuous speech recognition + TTS
- **AI Feedback Scoring** saved per interview in Firestore
- **Secure Authentication** (Email/Password + Session Cookies)
- **User Dashboard** to review interviews & feedback

---

## 🛠 Tech Stack

| Layer | Tools |
|------|-------|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS 4, shadcn-ui |
| AI | ai SDK + `@ai-sdk/google` (Gemini 2.0 Flash) |
| Backend/Auth | Firebase Web SDK + Firebase Admin SDK |
| DB | Firestore |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Firebase Project
- Gemini API Access

### Install & Run

```bash
npm install
npm run dev
```


## 📁 Project Structure
app/
api/
vapi/
generate/route.ts → Interview question generation via Gemini
(Protected layouts + session enforcement)

components/
AuthForm, Agent, Cards, Footer, etc.

lib/
actions/ → Server actions for auth, interviews, feedback

firebase/
client.ts → Firebase client initialization (auth + db)

next.config.ts
tsconfig.json
tailwind.config.ts
postcss.config.mjs


---

## 🔒 Authentication Flow

1. **User signs in** using Firebase Web SDK  
2. **Server generates a session cookie** using Firebase Admin  
3. **Protected pages check session** using `getCurrentUser()`  
4. **User profile & interview data** are retrieved from the Firestore `users` collection  

---

## 🎙 Interview Flow

### 1. Generate Interview
- API: `POST /api/vapi/generate`
- Creates interview metadata + AI-generated questions
- Saves everything in Firestore

### 2. Conduct Interview
**Agent component handles:**
- Microphone permissions
- Continuous voice recognition
- Detecting silence to switch turns
- Text-to-speech responses
- Real-time message chat display

### 3. AI Feedback
- `createFeedback` sends transcript to **Gemini**
- Gemini returns:
  - Score categories
  - Strengths
  - Areas for improvement
- Feedback is stored in Firestore and linked via `interviewId`

---

## 🧠 Future Enhancements

- Multi-language interview sessions  
- Resume-based question personalization  
- HR-style emotional tone evaluation  

