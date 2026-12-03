# Streak Checkpoint prototype (unofficial concept)

A clickable prototype for the Ascend Duolingo case. At a streak milestone, learners text an AI friend (Ethan, powered by Gemini) or try a voice call (design mock), see their real conversation level, and unlock a streak-based Super offer.

Not affiliated with Duolingo. No Duolingo logo or mascot.

## Files
- `public/index.html`: the prototype page
- `server.js`: serves the page and talks to Gemini (the API key stays on the server)
- `package.json`: tells Render how to start it

## Setup (about 30 minutes)

### 1. Get your Gemini API key
1. Go to https://aistudio.google.com and sign in.
2. Click **Get API key**, then **Create API key**. Copy it and keep it private.
3. Never paste the key into any file in this project or into GitHub.

### 2. Put the code on GitHub
1. Go to https://github.com and sign in (or create a free account).
2. Click **+** (top right), then **New repository**. Name it `streak-checkpoint`, choose **Private**, and click **Create repository**.
3. Click **uploading an existing file**.
4. Unzip the project and drag in everything inside it: `server.js`, `package.json`, `README.md` and the `public` folder.
5. Check that `public/index.html` appears inside a `public` folder, then click **Commit changes**.

### 3. Deploy on Render
1. Go to https://render.com and sign in with GitHub.
2. Click **New +**, then **Web Service**, and pick the `streak-checkpoint` repository.
3. Fill in:
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `node server.js`
   - **Instance type:** Free
4. Under **Environment Variables**, add:
   - Key `GEMINI_API_KEY`, Value: your key from step 1
5. Click **Create Web Service**. After 2-3 minutes you get a link like `https://streak-checkpoint.onrender.com`.

### 4. Test it
1. Open the link, click **Take the checkpoint**, then **Text with Ethan**.
2. The chat header should say **AI friend · live**. Type a message with a small mistake, e.g. "I go to the cinema yesterday".
3. If it says **demo mode**, open the service in Render, click **Logs**, and check that the key is set.

## Good to know
- **Free Render services fall asleep** after about 15 minutes with no visitors. The first visit then takes up to a minute to load. Open the link a few minutes before you present.
- **Demo mode checkbox:** scripted replies, as a backup if the AI or the internet fails mid-demo.
- **Limits built in:** each visitor can send 40 messages per 10 minutes, and the whole app 2,000 per day, so a shared link can't run up your Gemini bill.
- **Model:** uses `gemini-flash-latest`. If Google retires that name, the server finds a current Flash model on its own. To pick one yourself, add an environment variable `GEMINI_MODEL` on Render.
- **Changing Ethan:** his rules are at the top of `server.js` (`CHAT_RULES`). Edit the file on GitHub and Render redeploys automatically.
