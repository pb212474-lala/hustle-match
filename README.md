# HustleMatch - AI-Powered Side Hustle Finder

Find personalized side hustle opportunities based on your skills, available time, and location.

## Setup Instructions

### 1. Install Node.js
First, make sure you have Node.js installed on your computer. Download it from: https://nodejs.org/

### 2. Clone/Download the Project
You have the project files on GitHub at: https://github.com/pb212474-lala/hustle-match

### 3. Install Dependencies
Open a terminal/command prompt in the project folder and run:
```bash
npm install
```

### 4. Start the Development Server
Run:
```bash
npm run dev
```

This will start a local server and open the app in your browser automatically (usually at http://localhost:3000)

### 5. Get an API Key
To use Claude AI to generate hustle recommendations, you'll need an Anthropic API key:
1. Go to https://console.anthropic.com/
2. Sign up for a free account
3. Create an API key
4. Add your API key to the code (instructions below)

## Next Steps

1. **Add your Anthropic API key**: In `src/App.jsx`, find this line:
   ```javascript
   body: JSON.stringify({
      model: "claude-sonnet-4-20250514",
   ```
   You need to add authentication. Update the headers to include:
   ```javascript
   headers: { 
      "Content-Type": "application/json",
      "x-api-key": "YOUR_ANTHROPIC_API_KEY_HERE"
   },
   ```

2. **Test it out**: Select skills → time available → location → Get matches!

## Troubleshooting

**npm: command not found**
- This means Node.js isn't installed. Download from https://nodejs.org/

**Port 3000 is already in use**
- Change the port in `vite.config.js` or close the app using that port

**API errors**
- Make sure your Anthropic API key is correct
- Check that you have credits on your Anthropic account

## Features

✅ AI-powered hustle matching
✅ Personalized recommendations based on skills
✅ Time availability filtering
✅ Location-aware suggestions
✅ Mobile-friendly design
✅ Pro version for more matches

---

Made with ❤️ for side hustlers
