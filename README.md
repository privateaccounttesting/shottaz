# $hottaz - Vercel Version with Instant View Support

This is a fully automatic version that works with Vercel + Upstash, no manual file uploads needed!

## 🚀 Deployment Steps

1. **Sign up for Vercel** (free): https://vercel.com
2. **Create a new project on Vercel** and upload the `shottaz-vercel` folder
3. **Go to Upstash** (in Vercel Storage → Marketplace Database Providers → Upstash → Create)
4. **Create Redis Database** (free tier)
5. **In Upstash dashboard, find "REST API" section** and copy:
   - `UPSTASH_REDIS_REST_URL`
   - `UPSTASH_REDIS_REST_TOKEN`
6. **Add these to Environment Variables in Vercel** (Settings → Environment Variables)
   - Name: `UPSTASH_REDIS_REST_URL`, Value: [tvoje URL]
   - Name: `UPSTASH_REDIS_REST_TOKEN`, Value: [tvoje token]
7. **Redeploy the project!**

## 💡 How it Works

- **/index.html**: Your article editor
- **POST /api/save**: Saves the article to Upstash Redis
- **/article/:id**: Serves static HTML for the article (perfect for Telegram Instant View!)

## 📱 Telegram Instant View Setup

1. Publish your site to Vercel
2. Create a test article
3. Go to https://instantview.telegram.org/my
4. New Template → Paste the article URL
5. In the left editor, paste this:

```
~version: "2.0"
title: //h1
body: //section
```

6. Click **Process** and then **Publish**!

## 🎉 Done!

Now anyone can create articles, and they'll have working Instant View in Telegram!
