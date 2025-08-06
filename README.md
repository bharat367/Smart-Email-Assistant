# Smart Email Assistant

A full-stack application that helps users generate AI-powered email replies using Google's Gemini API. The project consists of three main components:

1. Spring Boot Backend (Smart-Email-Assistant)
2. React Frontend (Smart-Email-Frontend) 
3. Chrome Extension (Smart-Email-Ext)

## Features

- Generate AI-powered email replies
- Choose tone (Professional, Casual, Friendly)
- Chrome extension for Gmail integration
- Copy generated replies to clipboard
- Cross-platform web interface

## Tech Stack

- **Backend**: Java Spring Boot, WebFlux
- **Frontend**: React, Material-UI, Vite
- **Extension**: Vanilla JavaScript
- **API**: Google Gemini API

## Project Structure

```
Smart-Email-Assistant/    # Spring Boot Backend
├── src/
│   ├── main/
│   └── test/
├── pom.xml
└── application.properties

Smart-Email-Frontend/     # React Frontend
├── src/
│   ├── App.jsx
│   └── main.jsx
├── package.json
└── vite.config.js

Smart-Email-Ext/         # Chrome Extension
├── manifest.json
├── content.js
└── content.css
```

## Setup & Installation

### Backend Setup
1. Clone the repository
2. Set environment variables:
   ```
   GEMINI_URL=<your_gemini_api_url>
   GEMINI_KEY=<your_gemini_api_key>
   ```
3. Run the Spring Boot application:
   ```
   cd Smart-Email-Assistant
   ./mvnw spring-boot:run
   ```

### Frontend Setup
1. Install dependencies:
   ```
   cd Smart-Email-Frontend
   npm install
   ```
2. Start development server:
   ```
   npm run dev
   ```

### Chrome Extension Setup
1. Open Chrome Extensions page (chrome://extensions/)
2. Enable Developer Mode
3. Click "Load unpacked" and select the Smart-Email-Ext folder

## Usage

1. **Web Interface**: 
   - Visit the frontend URL (default: http://localhost:5173)
   - Paste email content
   - Select tone (optional)
   - Click "Generate Reply"

2. **Chrome Extension**:
   - Open Gmail
   - Click "AI Reply" button in compose window
   - Wait for generated response
