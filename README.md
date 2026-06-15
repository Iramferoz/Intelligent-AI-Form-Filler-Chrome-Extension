# RoseFill - Intelligent AI Form Filler Chrome Extension

RoseFill is a Chrome extension plus Node.js backend that detects fields on web pages, maps them to a saved user profile with AI, and fills the page automatically. It supports common profile, contact, academic, and ID fields such as CNIC, university, degree pursued, CGPA, graduation year, major, LinkedIn, and skills.

## Repository Structure

```text
AI-Form-Filler/
  backend/      Express API and OpenRouter mapping service
  extension/    Chrome extension popup, options page, background worker, and content script
  frontend/     React profile form prototype
```

## Requirements

- Node.js 18 or newer
- npm
- Google Chrome or another Chromium-based browser
- OpenRouter API key for AI-powered mapping

## Setup Guide

1. Clone the repository.

```bash
git clone <your-github-repo-url>
cd AI-Form-Filler
```

2. Install backend dependencies.

```bash
cd backend
npm install
```

3. Create the backend environment file.

```bash
cp ../.env.example .env
```

Then set:

```text
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

4. Start the backend.

```bash
npm start
```

The API runs at `http://localhost:5000`. Visit `http://localhost:5000/` to confirm the server is running.

5. Load the Chrome extension.

- Open `chrome://extensions`
- Enable `Developer mode`
- Select `Load unpacked`
- Choose the `extension/` folder
- Open the extension popup, add your profile details, and save
- Open the extension settings page and add your OpenRouter API key

## Linting and Quality Checks

Run the repository syntax check from the project root:

```bash
npm run lint
```

Or run backend-only checks:

```bash
cd backend
npm run lint
```

These checks validate the JavaScript files with Node's built-in syntax checker. They are intentionally dependency-light so reviewers can run them quickly after cloning.

## Backend API

### `GET /`

Health check endpoint.

### `POST /ai/map`

Maps detected form fields to a saved profile.

Request body:

```json
{
  "profile": {
    "name": "Avery Morgan",
    "email": "avery@example.com",
    "cnic": "35202-1234567-8",
    "university": "University of the Punjab",
    "degreePursued": "BS Computer Science",
    "cgpa": "3.72"
  },
  "fields": [
    {
      "label": "Full Name",
      "name": "full_name",
      "type": "text"
    }
  ]
}
```

Response:

```json
{
  "success": true,
  "aiResponse": {
    "Full Name": "Avery Morgan"
  }
}
```

## GitHub Repository Checklist

- Keep `.env` files out of Git.
- Keep `node_modules/`, build output, logs, and packaged extension ZIP files out of Git.
- Run `npm run lint` before committing.
- Commit source files, `package.json`, `package-lock.json`, `README.md`, and `.env.example`.
- Add screenshots or a demo video to the repository if this is submitted for review.

## Notes

- The extension stores profile data locally in Chrome storage.
- `backend/list.js` is an optional Gemini model-listing helper. The main backend uses OpenRouter through `backend/openaiService.js`.
- The `frontend/` folder is a prototype profile form and currently does not include its own package setup.
