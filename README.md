# Margin Notes — Setup Guide

## Step-by-step: Get your blog live in 20 minutes

---

### Step 1 — Create a GitHub account (5 min)
1. Go to github.com
2. Click "Sign up" — use any email
3. Verify your email and log in

---

### Step 2 — Create a new repository (2 min)
1. On GitHub, click the "+" icon (top right) → "New repository"
2. Name it: `margin-notes` (or anything you like)
3. Set it to **Public**
4. Click "Create repository"

---

### Step 3 — Upload these files (3 min)
1. On your new repository page, click "uploading an existing file"
2. Drag the entire contents of this zip (all files and folders) into the upload area
3. Click "Commit changes"

**Important:** Make sure the folder structure looks like this in GitHub:
```
index.html
netlify.toml
admin/
  index.html
  config.yml
posts/
  2026-06-01-on-rereading.md
  (and other .md files)
```

---

### Step 4 — Connect to Netlify (5 min)
1. Go to netlify.com → Sign up with your GitHub account
2. Click "Add new site" → "Import an existing project"
3. Choose GitHub → select your `margin-notes` repository
4. Leave all settings as default → click "Deploy site"
5. Wait ~1 minute → Netlify gives you a URL like `random-name.netlify.app`

**Your blog is now live!**

---

### Step 5 — Enable the admin panel (5 min)
This lets you write posts from a nice editor at yoursite.com/admin

1. In Netlify → go to "Site configuration" → "Identity"
2. Click "Enable Identity"
3. Under "Registration" → set to "Invite only"
4. Scroll to "Git Gateway" → click "Enable Git Gateway"
5. Go to "Identity" tab → click "Invite users" → invite your own email
6. Check your email → accept the invite → set a password
7. Now go to `yoursite.com/admin` → log in → start writing!

---

### Step 6 — Custom domain (optional, costs ~₹1000/year)
1. Buy a domain on namecheap.com (e.g. yourname.com)
2. In Netlify → Domain management → Add custom domain
3. Follow Netlify's instructions to point the domain — takes ~10 min

---

## Writing new posts
- Go to `yoursite.com/admin`
- Log in with your email/password
- Click "New Post" → write → click "Publish"
- The post automatically appears on your blog within seconds

## Updating the "Currently" section
Open `index.html` and find the "Currently" section (~line 280).
Change the Reading/Thinking/Listening values to whatever is current.
Then re-upload the file to GitHub (drag and drop again).
