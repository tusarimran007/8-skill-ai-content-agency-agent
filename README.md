# 🚀 8-Skill Autonomous AI Content Agency Agent (n8n + Google Gemini)

An end-to-end automated content agency workflow built with **n8n**, **Google Gemini 2.5 Flash**, **Google Sheets**, and **Gmail**. It takes client content briefs via a form, generates brand-aligned content across 8 specialized skills, logs outputs in a database, and delivers the final draft directly to the client's inbox—with zero manual intervention.

<img width="1700" height="896" alt="8-Skill Autonomous Content Agency Agent" src="https://github.com/user-attachments/assets/fdfd8dc5-e8fc-46d0-a7c5-72f416f4a726" />

## ✨ 8 Core Content Skills Included
1. **Brand Voice Training**
2. **SEO Blog Production**
3. **Persuasive Product Descriptions**
4. **Platform-Specific Social Media Posts**
5. **High-Converting Email Content**
6. **Content Repurposing**
7. **Bulk Generation**
8. **AI + Human Editing**

## ⚙️ How It Works
1. **Client Intake:** Client submits a Google Form with brand voice, content type, topic, target audience, and email.
2. **Database Trigger:** Data syncs to Google Sheets (`Sheet1`) with status set to `Generate`.
3. **AI Processing (n8n):** n8n detects pending tasks and triggers the custom **AI Agency Agent** powered by **Google Gemini**.
4. **Auto-Save & Delivery:** The generated content is saved back to Google Sheets, status updates to `Done`, and the final content is emailed via Gmail.

## 🛠️ Tech Stack
* **Workflow Automation:** n8n
* **LLM & AI Agent:** Google Gemini (2.5 Flash)
* **Database & Intake:** Google Forms & Google Sheets
* **Email Delivery:** Gmail API

## 📥 How to Use
1. Download the `AI_Content_Agency_Master.json` file from this repository.
2. Import it into your **n8n** workspace (`Workflows > Import from File`).
3. Connect your **Google Sheets**, **Google Gemini API**, and **Gmail** credentials.
4. Activate the workflow!
