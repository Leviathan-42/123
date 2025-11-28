# Minecraft Server Checker Discord Bot

A Discord bot that checks if your Minecraft server is online by testing if port 25565 is open on the specified IP address.

## Features

- ✅ Check if Minecraft server port (25565) is open
- 📋 Get server information (IP and port)
- ⏰ Timestamp of last check
- 🎯 Simple slash commands
- ☁️ Free hosting setup included!

---

## 🔒 Security Note

**IMPORTANT:** Your `.env` file contains your bot token (like a password). 
- ✅ The `.gitignore` file is already set up to **prevent** `.env` from being uploaded to GitHub
- ✅ When you push to GitHub, your `.env` file stays on your computer only
- ✅ For hosting (Railway), you'll add the environment variables directly in their dashboard, not through GitHub
- ❌ **NEVER** share your bot token or commit `.env` to git

---

## 🚀 Complete Setup Guide (From Scratch)

### **PART 1: Create Discord Bot Application**

#### Step 1: Go to Discord Developer Portal
1. Open your browser and go to: https://discord.com/developers/applications
2. Log in with your Discord account

#### Step 2: Create New Application
1. Click the **"New Application"** button (top right)
2. Give it a name (e.g., "Minecraft Server Checker")
3. Click **"Create"**

#### Step 3: Get Your Bot Token
1. In the left sidebar, click **"Bot"**
2. Click **"Add Bot"** → **"Yes, do it!"**
3. Under **"Token"**, click **"Reset Token"** → **"Yes, do it!"**
4. Click **"Copy"** to copy your bot token
   - ⚠️ **SAVE THIS TOKEN SOMEWHERE SAFE!** You'll need it later
   - Don't share it with anyone!

#### Step 4: Enable Bot Settings
1. Scroll down to **"Privileged Gateway Intents"**
2. Enable **"Message Content Intent"** (if available)
3. Click **"Save Changes"**

#### Step 5: Get Your Client ID
1. In the left sidebar, click **"General Information"**
2. Copy the **"Application ID"** (this is your Client ID)
   - ⚠️ **SAVE THIS TOO!** You'll need it later

#### Step 6: Invite Bot to Your Server
1. In the left sidebar, click **"OAuth2"** → **"URL Generator"**
2. Under **"Scopes"**, check:
   - ✅ `bot`
   - ✅ `applications.commands`
3. Under **"Bot Permissions"**, check:
   - ✅ `Send Messages`
   - ✅ `Use Slash Commands`
4. Scroll down and copy the **"Generated URL"** at the bottom
5. Paste the URL in a new browser tab
6. Select your Discord server
7. Click **"Authorize"**
8. Complete any CAPTCHA if prompted

✅ **Your bot is now in your server!** (It will be offline until we deploy it)

---

### **PART 2: Set Up Code Locally (For Testing)**

#### Step 7: Install Node.js
1. Go to: https://nodejs.org/
2. Download the **LTS version** (recommended)
3. Install it (just click Next, Next, Next)
4. Open a new terminal/command prompt
5. Verify installation:
   ```bash
   node --version
   npm --version
   ```
   (You should see version numbers)

#### Step 8: Install Dependencies
1. Open terminal/command prompt in your bot folder
2. Run:
   ```bash
   npm install
   ```
   (This will install discord.js and other packages)

#### Step 9: Create .env File
1. In your bot folder, create a new file named `.env` (no extension!)
2. Open it in a text editor and add:
   ```
   DISCORD_TOKEN=paste_your_bot_token_here
   CLIENT_ID=paste_your_client_id_here
   ```
3. Replace `paste_your_bot_token_here` with the token you copied in Step 3
4. Replace `paste_your_client_id_here` with the Client ID you copied in Step 5
5. Save the file

#### Step 10: Test Locally (Optional)
1. In terminal, run:
   ```bash
   npm start
   ```
2. You should see: `✅ Bot is online! Logged in as YourBotName#1234`
3. Go to Discord and try `/check` command
4. If it works, press `Ctrl+C` to stop the bot

---

### **PART 3: Deploy to Free Hosting (Railway)**

#### Step 11: Create GitHub Account (If Needed)
1. Go to: https://github.com/
2. Sign up for a free account (if you don't have one)

#### Step 12: Create GitHub Repository
1. On GitHub, click the **"+"** icon → **"New repository"**
2. Name it: `minecraft-server-checker-bot`
3. Make it **Public** (free hosting requires public repos)
4. Click **"Create repository"**

#### Step 13: Upload Code to GitHub
1. In your bot folder, open terminal/command prompt
2. Run these commands one by one:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/minecraft-server-checker-bot.git
   git push -u origin main
   ```
   (Replace `YOUR_USERNAME` with your GitHub username)
   - If asked for login, use GitHub username and a Personal Access Token (not password)

   ✅ **Security Note:** Your `.env` file is automatically ignored by git (it's in `.gitignore`), so your bot token will **NOT** be uploaded to GitHub. This is safe!

#### Step 14: Sign Up for Railway
1. Go to: https://railway.app/
2. Click **"Start a New Project"**
3. Sign up with **GitHub** (easiest option)
4. Authorize Railway to access your GitHub

#### Step 15: Deploy on Railway
1. In Railway dashboard, click **"New Project"**
2. Select **"Deploy from GitHub repo"**
3. Find and select your `minecraft-server-checker-bot` repository
4. Railway will automatically detect it's a Node.js project

#### Step 16: Add Environment Variables
1. In Railway, click on your project
2. Click on the service (your bot)
3. Go to **"Variables"** tab
4. Click **"New Variable"**
5. Add these two variables:
   - Name: `DISCORD_TOKEN` → Value: (paste your bot token from your local `.env` file)
   - Name: `CLIENT_ID` → Value: (paste your client ID from your local `.env` file)
6. Click **"Add"** for each

   ⚠️ **IMPORTANT:** You're adding these values directly in Railway's dashboard. Your `.env` file stays on your computer and is **NEVER** uploaded to GitHub (it's in `.gitignore`).

#### Step 17: Deploy!
1. Railway will automatically start deploying
2. Wait 1-2 minutes for it to build and deploy
3. Check the **"Deployments"** tab - you should see "Deploy Successful"
4. Check the **"Logs"** tab - you should see: `✅ Bot is online! Logged in as...`

✅ **Your bot is now running 24/7 for FREE!**

---

### **PART 4: Test Your Bot**

1. Go to your Discord server
2. Type `/check` and press Enter
3. The bot should respond with server status!

---

## 🎮 Commands

- `/check` - Check if the Minecraft server is online
- `/serverinfo` - Display server IP and port information

---

## ⚙️ Configuration

The server IP and port are configured in `bot.js`:
- Server IP: `35.138.243.230`
- Server Port: `25565`
- Timeout: `5000ms` (5 seconds)

To change these, edit `bot.js` and look for:
```javascript
const SERVER_IP = '35.138.243.230';
const SERVER_PORT = 25565;
```

---

## 🔄 Updating Your Bot

If you make changes to the code:
1. Edit files locally
2. Commit and push to GitHub:
   ```bash
   git add .
   git commit -m "Updated bot"
   git push
   ```
3. Railway will automatically redeploy!

---

## 🆓 Free Hosting Alternatives

If Railway doesn't work for you, try these:

### **Render** (Alternative)
1. Go to: https://render.com/
2. Sign up with GitHub
3. New → Web Service
4. Connect your GitHub repo
5. Add environment variables
6. Deploy!

### **Replit** (Alternative)
1. Go to: https://replit.com/
2. Create new Repl → Import from GitHub
3. Add secrets (environment variables)
4. Click Run!

---

## 📝 Notes

- Railway gives you **$5 free credit** per month (plenty for a small bot)
- The bot checks if the port is open, which indicates the server is running
- Some firewalls may block connections even if the server is running
- The timeout is set to 5 seconds to prevent long waits

---

## 🆘 Troubleshooting

**Bot is offline:**
- Check Railway logs for errors
- Verify environment variables are set correctly
- Make sure bot token is correct

**Commands not working:**
- Wait a few minutes after inviting bot (Discord needs time to sync)
- Try kicking and re-inviting the bot

**Deployment fails:**
- Check that all files are pushed to GitHub
- Verify `package.json` is correct
- Check Railway logs for specific errors

---

## 🎉 You're Done!

Your bot should now be running 24/7 and checking your Minecraft server status!

