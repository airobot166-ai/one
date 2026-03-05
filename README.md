# Sky High Roofing — Vercel Deployment

## Setup Instructions

### 1. Push to GitHub
Upload all files to a GitHub repository keeping the folder structure:
```
index.html
vercel.json
package.json
api/
  chat.js
```

### 2. Deploy on Vercel
1. Go to vercel.com → Add New Project
2. Import your GitHub repo
3. Framework Preset → **Other**
4. Click **Deploy**

### 3. Add Your Anthropic API Key (IMPORTANT)
After deploying:
1. Go to your Vercel project → **Settings** → **Environment Variables**
2. Add a new variable:
   - Name: `ANTHROPIC_API_KEY`
   - Value: your Anthropic API key (get it from console.anthropic.com)
3. Click **Save**
4. Go to **Deployments** → click the 3 dots on latest → **Redeploy**

The chatbot will now work on your live site!
