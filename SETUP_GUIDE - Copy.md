# 🚀 LexiMind Setup Guide

## ❌ Current Issue: Analysis Not Working

**Error:** `AI service unavailable: LOVABLE_API_KEY not configured`

**Cause:** The `LOVABLE_API_KEY` environment variable is missing from your `.env` file.

---

## ✅ How to Fix

### Step 1: Get Your Lovable API Key

1. Go to your Lovable workspace: https://lovable.dev/workspace/settings
2. Navigate to **Settings** → **API Keys**
3. Copy your API key

### Step 2: Add the API Key to .env

Open the `.env` file and replace this line:
```bash
LOVABLE_API_KEY="YOUR_LOVABLE_API_KEY_HERE"
```

With your actual API key:
```bash
LOVABLE_API_KEY="your_actual_api_key_from_lovable"
```

### Step 3: Restart the Development Server

After adding the API key:
1. Stop the current server (Ctrl+C)
2. Restart with: `npm run dev`
3. Try uploading a PDF again

---

## 🔍 Verification

After adding the API key, you should see:
- ✅ No more "LOVABLE_API_KEY not configured" errors
- ✅ AI analysis completes successfully
- ✅ Toast notifications showing progress
- ✅ Analysis results displayed in 30-60 seconds

---

## 📋 Complete Environment Variables Checklist

Your `.env` file should have:

```bash
# Supabase Configuration (✅ Already configured)
SUPABASE_PUBLISHABLE_KEY="..."
SUPABASE_URL="..."
VITE_SUPABASE_PROJECT_ID="..."
VITE_SUPABASE_PUBLISHABLE_KEY="..."
VITE_SUPABASE_URL="..."

# Lovable AI Configuration (❌ MISSING - ADD THIS)
LOVABLE_API_KEY="your_actual_api_key_here"
```

---

## 🎯 What Each Key Does

| Variable | Purpose | Status |
|----------|---------|--------|
| `SUPABASE_URL` | Database connection | ✅ Configured |
| `SUPABASE_PUBLISHABLE_KEY` | Database authentication | ✅ Configured |
| `LOVABLE_API_KEY` | AI analysis (Gemini) | ❌ **MISSING** |

---

## 🔐 Security Notes

- ✅ Never commit `.env` file to git (already in `.gitignore`)
- ✅ Keep your API keys private
- ✅ Don't share API keys in screenshots or logs
- ✅ Rotate keys if accidentally exposed

---

## 🧪 Testing After Setup

Once you've added the API key:

1. **Upload a test PDF**
   - Should extract text successfully
   - Should show progress notifications

2. **Wait for analysis**
   - Should complete in 30-60 seconds
   - Should show "Analysis complete!" message

3. **Check the results**
   - Should see case title
   - Should see classification
   - Should see summary, entities, timeline, verdict

---

## 🐛 Troubleshooting

### Still getting "LOVABLE_API_KEY not configured"?
- ✅ Check the `.env` file is in the root directory
- ✅ Verify the key is on a new line
- ✅ Ensure no extra spaces around the key
- ✅ Restart the development server

### Getting "AI credits exhausted"?
- Check your Lovable workspace credit balance
- Add more credits in workspace settings
- Contact Lovable support if needed

### Getting "AI rate limit reached"?
- Wait a few minutes before retrying
- Check if you're making too many requests
- Consider implementing rate limiting

---

## 📞 Need Help?

### Where to Get Your API Key
1. **Lovable Dashboard:** https://lovable.dev/workspace/settings
2. **API Keys Section:** Look for "API Keys" or "Integrations"
3. **Generate New Key:** If you don't have one, create a new API key

### If You Don't Have Access
- Contact your Lovable workspace administrator
- Or sign up for a Lovable account at https://lovable.dev

---

## ✅ Quick Checklist

Before running the project:

- [ ] Supabase URL configured
- [ ] Supabase publishable key configured
- [ ] **Lovable API key configured** ← **YOU ARE HERE**
- [ ] `.env` file in root directory
- [ ] Development server restarted
- [ ] Test PDF ready to upload

---

## 🎉 Once Configured

After adding the API key, your application will:
- ✅ Extract text from PDFs (2-5 seconds)
- ✅ Perform instant analysis (5-10 seconds)
- ✅ Enhance with AI (30-60 seconds)
- ✅ Show progress notifications
- ✅ Display comprehensive results

---

## 📝 Example .env File

```bash
# Supabase Configuration
SUPABASE_PUBLISHABLE_KEY="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
SUPABASE_URL="https://pwitpuzrtvhvvgsqilfy.supabase.co"
VITE_SUPABASE_PROJECT_ID="pwitpuzrtvhvvgsqilfy"
VITE_SUPABASE_PUBLISHABLE_KEY="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
VITE_SUPABASE_URL="https://pwitpuzrtvhvvgsqilfy.supabase.co"

# Lovable AI Configuration
LOVABLE_API_KEY="lovable_sk_1234567890abcdef"  # ← Replace with your actual key
```

---

**Status:** ⏳ Waiting for API key configuration  
**Next Step:** Add your Lovable API key to `.env` file  
**Then:** Restart the server and test!
