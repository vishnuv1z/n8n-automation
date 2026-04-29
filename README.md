# 🤖 AI Social Media Automation — n8n Workflow

Automatically generate and post AI-created images with captions to your Facebook Page on a schedule — fully automated using n8n, OpenAI, and Cloudinary.

---

## 🔁 Workflow Overview

```
Schedule Trigger → Idea Generator → Caption Generator → Image Generator → Base64 to Image → Cloudinary → Facebook Upload
```

| Node | Tool | Purpose |
|------|------|---------|
| Schedule Trigger | n8n built-in | Runs the workflow on a set schedule |
| Idea Generator | OpenAI API (HTTP) | Generates a unique post idea |
| Caption Generator | OpenAI API (HTTP) | Writes a Facebook caption for the idea |
| Image Generator | OpenAI DALL-E API (HTTP) | Creates an AI image based on the idea |
| Base64 to Image | n8n built-in | Converts base64 image data to a file |
| Cloudinary | HTTP Request | Uploads the image to Cloudinary |
| Facebook Upload | HTTP Request | Posts the image + caption to your Facebook Page |

---

## ✅ Prerequisites

Before importing the workflow, make sure you have accounts and API keys for the following:

- [n8n](https://n8n.io) (cloud or self-hosted)
- [OpenAI](https://platform.openai.com) — for idea, caption, and image generation
- [Cloudinary](https://cloudinary.com) — for image hosting
- [Meta Developer Account](https://developers.facebook.com) — for posting to Facebook

---

## 🛠️ Setup Guide

### 1. OpenAI API Key

1. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Create a new secret key
3. Copy it — you'll paste it into the HTTP Request nodes for Idea Generator, Caption Generator, and Image Generator as a Bearer token in the Authorization header

### 2. Cloudinary Setup

1. Sign up at [cloudinary.com](https://cloudinary.com)
2. From your dashboard, note your **Cloud Name**
3. Go to **Settings → Upload → Upload Presets**
4. Click **Add upload preset**, set Signing Mode to **Unsigned**, save it
5. Note the preset name (e.g. `n8n_upload`)
6. In the Cloudinary HTTP node, replace:
   - `YOUR_CLOUD_NAME` with your cloud name
   - `YOUR_UPLOAD_PRESET` with your preset name

### 3. Facebook Page Access Token

1. Go to [developers.facebook.com/tools/explorer](https://developers.facebook.com/tools/explorer)
2. Select your Meta App (create one if needed)
3. Under **User or Page**, select your Facebook Page
4. Add these permissions:
   - `pages_manage_posts`
   - `pages_read_engagement`
5. Click **Generate Access Token** and copy it
6. Note your **Page ID** (visible in the response or your page URL)
7. In the Facebook Upload HTTP node, replace:
   - `YOUR_PAGE_ID` with your page ID
   - `YOUR_ACCESS_TOKEN` with the token

> ⚠️ Page Access Tokens expire. For permanent tokens, use the [Token Debugger](https://developers.facebook.com/tools/debug/accesstoken/) to extend or generate a long-lived token.

### 4. Import the Workflow

1. Open the workflow.txt
2. Copy the entire file
3. Paste it in the n8n workflow interface
4. Update all placeholder values (API keys, page ID, tokens, cloud name)
5. Click **Publish** to activate

---

## ⚙️ Configuration

### Change Posting Schedule
Open the **Schedule Trigger** node and set your preferred interval (hourly, daily, etc.)

### Change Post Topics
In the **Idea Generator** node, edit the prompt:
```
Generate one unique viral Facebook post idea. Pick a random topic from: business, fitness, mindset, travel, food, technology, relationships, money, creativity, productivity. Make it specific and different every time. One sentence only.
```
Replace or add topics to suit your page niche.

### Change Image Style
In the **Image Generator** node, edit the prompt to match your preferred visual style.

---

## 🔐 Environment Variables (Optional)

Instead of hardcoding tokens in nodes, you can store them as n8n credentials or variables:

- Go to **Settings → Variables** in n8n
- Add `OPENAI_API_KEY`, `CLOUDINARY_CLOUD_NAME`, `FB_PAGE_ACCESS_TOKEN`, `FB_PAGE_ID`
- Reference them in nodes using `{{ $vars.VARIABLE_NAME }}`

---

## 📌 Notes

- OpenAI DALL-E image generation costs credits — monitor your usage at [platform.openai.com/usage](https://platform.openai.com/usage)
- Facebook Page Access Tokens from Graph API Explorer are short-lived (~1 hour). Use Meta Business Suite or a long-lived token for production
- Cloudinary free tier allows 25GB storage and 25GB bandwidth per month

---

## Thankyou 😊