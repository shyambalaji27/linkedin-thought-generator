# LinkedIn Thought Generator (Windows 11, PowerShell)

React, Vite and Tailwind frontend; Express backend; Gemini and Google Speech-to-Text.

## Run
Install Node.js 22 LTS or newer. In the project folder:

    cd backend
    npm ci
    Copy-Item .env.example .env
    npm run dev

In a second terminal:

    cd frontend
    npm ci
    npm run dev

Open http://localhost:5173. Restart the backend after editing `.env`.

## Gemini
Create a key at https://aistudio.google.com/apikey and set `GEMINI_API_KEY` in `backend\.env`. Without it you get Demo Mode. Quotas and billing apply.

## Speech-to-Text
1. In Google Cloud Console create a project, enable billing and the Cloud Speech-to-Text API.
2. Create a service account and a JSON key.
3. Save the key OUTSIDE this folder and set `GOOGLE_APPLICATION_CREDENTIALS=C:/keys/speech.json`.

`SPEECH_LANGUAGE` sets the spoken language. Audio is limited to 60 seconds and 8 MB.

## Check each mode
Text: type and generate. Image: choose a picture and generate. Audio: upload or record, Transcribe, edit, generate.

## Troubleshooting
- Cannot connect: start the backend; keep PORT=5000 (or update vite.config.js).
- Model not found: change `GEMINI_MODEL`.
- Speech not configured: check the key file path.
- Microphone blocked: allow it in the browser's site settings.

## Production
`npm run build` creates `frontend/dist`. Hosting it needs an `/api` proxy to the backend, plus authentication before any public deployment.
