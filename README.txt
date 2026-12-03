JARVIS — iPad-only starter

WHAT THIS IS
A single-page, iPad-friendly Jarvis-style web app. It has a futuristic dashboard, Gemini AI chat, local conversation history, speech output, microphone speech recognition where supported, Arduino mode, web-search shortcut, and Kasa shortcut.

IMPORTANT LIMITS
- This is a browser app, not a native iPad app.
- It requires internet and a Gemini API key. Free-tier availability and quotas are controlled by Google and can change.
- The API key is stored in Safari local storage and sent directly from the browser to Google. This is convenient for a private personal prototype but is NOT secure for a public website. Do not share the site publicly with your key saved.
- The browser's speech recognition support varies. It is not a continuously running “Hey Jarvis” wake-word listener and cannot reliably listen in the background or while the iPad is locked.
- The web search button opens DuckDuckGo in a separate tab; it does not silently browse pages and summarize them inside chat yet.
- Kasa button opens Kasa. Direct device control needs a supported integration/bridge; this starter does not directly control switches.
- Local memory means recent chat history saved in this browser. It is not cloud sync and can be lost if Safari website data is cleared.

SETUP
1. Unzip this folder using the iPad Files app.
2. Host index.html on a static HTTPS website. HTTPS is important for microphone permissions and Home Screen web-app behavior.
3. Open the hosted page in Safari.
4. Tap Settings. Create a Gemini API key at https://aistudio.google.com/app/apikey and paste it into the key field, then tap Save on this iPad.
5. Start chatting. Allow microphone access if Safari asks.
6. To add it to the Home Screen: Safari Share button → Add to Home Screen → Add.

MODEL
The app currently calls Google's Gemini Developer API using gemini-2.5-flash. If Google changes model availability, update the model name in index.html.

PRIVACY
Chat prompts and recent conversation context are sent to Google's Gemini API. Search queries typed into the search shortcut are sent to DuckDuckGo. Your browser stores the API key and chat history locally on this iPad.
