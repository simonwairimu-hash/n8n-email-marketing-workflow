<img width="1218" height="415" alt="image" src="https://github.com/user-attachments/assets/c6ea16bf-d903-4dd1-aa8d-6627212fda3d" />

# ✉️ AI-Powered Email Marketing Automation Tool

This project automates an intelligent email marketing workflow using AI to understand customer messages and respond accordingly — with or without a coupon. It’s ideal for businesses looking to handle large volumes of customer communication in a personalized and scalable way.

The workflow simulates a real-world campaign by preparing dummy data, extracting insights using OpenAI, applying logical decision-making, and dynamically generating HTML emails to be sent to customers.

---

## 🧠 Key Features

* AI-based message understanding using OpenAI Chat models  
* Automatic coupon code generation (mocked for testing)  
* Dynamic branching logic to decide whether to send coupon or not  
* Two distinct email templates: with coupon and without  
* Automated email delivery via configured email service  
* Fully modular and adaptable for real data and production use  

---

## 🔁 Workflow Overview

The automation process is broken down into 6 logical stages:

---

### 1️⃣ Get and Prepare Dummy Data

*Simulates real-world input data for testing and demonstration purposes.*

* Start trigger (e.g. scheduled run or webhook)
* Download a sample JSON/text dataset
* Extract and parse message content
* Send prepared data for AI analysis

---

### 2️⃣ Let GPT Do the Heavy Work

*Uses OpenAI's Chat model to extract intent and relevant details.*

* Analyze incoming message
* Determine if customer is requesting a coupon
* Return structured results with extracted intent and context

---

### 3️⃣ Validate Required Info

*Ensures minimum data requirements are met before continuing.*

* Check if the message is valid
* Confirm intent classification was successful
* Verify presence of customer email or ID

---

### 4️⃣ Branch Logic Based on Intent

*Routes the workflow depending on whether a coupon was requested.*

* If coupon was requested:
  * Mock the generation of a fake coupon code
  * Prepare the HTML email **with coupon**
  
* If no coupon requested:
  * Use the HTML email **without coupon**

---

### 5️⃣ Generate Dynamic Email Content

*Chooses and renders the appropriate email template:*

* Email Template A — No coupon
* Email Template B — With coupon

Templates can be customized to include logos, branding, and messaging tone.

---

### 6️⃣ Send the Final Email

*Sends the email to the customer using the selected template.*

* Merge content with contact details
* Use email node to send the message (SMTP, Gmail, or transactional email API)

---

## 🛠️ Technologies Used

* **OpenAI API** – Language analysis and intent detection
* **n8n / Zapier / Make** – Workflow automation platform
* **SMTP or Email API** – For sending final email
* **Markdown/HTML** – For templating email content
* **Dummy Data Source** – For simulation and testing

---

## ⚙️ Getting Started

To run this workflow yourself:

1. **Create accounts** on OpenAI and your preferred email service
2. **Obtain API keys** for OpenAI and the email platform
3. **Use n8n, Zapier, or Make** to replicate the workflow visually
4. **Configure your templates** and endpoints
5. **Replace dummy data** with live input (e.g., webhooks, CRM exports, etc.)
