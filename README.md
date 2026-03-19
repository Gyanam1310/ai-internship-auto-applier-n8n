# 🚀 Auto AI Internship Applier (n8n Workflow)

An automated workflow built using **n8n**, **Google Gemini AI**, **Google Sheets**, and **Gmail** to streamline internship applications.
When a new row is added to a Google Sheet, the system generates a personalized application email using AI and sends it automatically to the hiring manager.

---

## 📌 Overview

This workflow eliminates manual effort in applying for internships by:

* Monitoring new internship entries in Google Sheets
* Using AI to generate personalized application emails
* Sending emails automatically via Gmail
* Enabling structured and scalable job application tracking

---

## ⚙️ Workflow Architecture

```plaintext
Google Sheets Trigger → AI Processing (Gemini) → Structured Output → Gmail
```

---

## 🧠 Features

* 📥 Auto-trigger on new internship entry
* 🤖 AI-generated personalized email content
* 📧 Automatic email sending via Gmail
* 📊 Structured input from Google Sheets
* ⚡ Fully automated application pipeline

---

## 🛠️ Tech Stack

* **n8n** – Workflow automation
* **Google Gemini API** – AI email generation
* **Google Sheets API (OAuth2)** – Input trigger
* **Gmail API (OAuth2)** – Sending emails

---

## 🔑 Credentials Required

* Google Gemini API Key
* Google Sheets OAuth2
* Gmail OAuth2

---

## 📂 Google Sheet Structure

Create a sheet named **My Job Applications** with the following columns:

* Full Name
* Email
* Position Applied
* Details
* Experience (Years)
* Skills
* CompanyName
* HiringManagerEmail
* JobPostURL

---

## 🧩 AI Prompt Functionality

The AI is used to:

* Generate a short, professional internship application email
* Personalize content using candidate details
* Maintain formal and enthusiastic tone

---

## 📦 Output Format (Structured JSON)

```json
{
  "to": "hr@examplecompany.com",
  "subject": "Application for Internship Role",
  "body": "Generated personalized email body"
}
```

---

## ▶️ How It Works

1. A new row is added to Google Sheets
2. Workflow triggers automatically
3. Job + personal details are passed to Gemini
4. AI generates structured email content
5. Gmail node sends the email to the hiring manager

---

## 📈 Use Cases

* Internship application automation
* AI-assisted email generation
* Job tracking systems
* Personal productivity workflows

---

## 🧠 Key Learnings

* Event-driven workflow design using n8n
* API Key vs OAuth2 authentication
* Prompt engineering for structured AI outputs
* Integration of AI with real-world automation
* Building scalable automation pipelines

---

## 🔥 Future Improvements

* Email tracking (opened / replied)
* Auto-follow-up emails
* Multi-company batch applications
* Dashboard for application status

---

## 📎 Notes

* Credentials are not included for security reasons
* Configure your own API keys and OAuth credentials in n8n
* Ensure correct data in Google Sheets before triggering automation

---

## ⭐ If you found this useful

Give it a star and feel free to fork!
