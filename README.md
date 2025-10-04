<img width="708" height="365" alt="image" src="https://github.com/user-attachments/assets/d53e49e6-aac5-4156-b8ee-dbc5a9a6e41f" />

# 🔍 Multi-Platform Price Tracker & Deal Alert Bot

Track product prices across top e-commerce platforms like **Amazon, Wayfair, and Lowe's** using **Bright Data**, and send automated **AI-generated Telegram alerts** when the best deals are found.

This solution is built for **affiliate marketers**, **resellers**, and **deal-hunting platforms** that need **real-time pricing intelligence** and actionable promo messages.

---

## ✨ Key Features

- 🔎 **Multi-Platform Scraping**: Supports Amazon, Wayfair, Lowe's, and more  
- ⚡ **Bright Data Integration**: Access structured product snapshots in real time  
- 📢 **AI-Powered Alerts**: Generates Telegram-ready promo messages using AI (Claude or other LLMs)  
- 🧠 **Lowest Price Logic**: Compares and finds the cheapest option across platforms  
- 📈 **Data Merge & Processing**: Combines outputs into a clean, unified format  
- 🔄 **Keyword-Driven Search**: Triggered by user input via form  
- 📦 **Scalable Design**: Easily expandable to more marketplaces  
- 🧼 **Clean Output**: Auto-cleans and formats price, title, and URL  

---

## 🎯 Workflow Summary

### ✅ Input

- **Search Keywords**: User-defined (via form trigger in n8n)
- **Platform Sources**: Amazon, Wayfair, Lowe's, etc.
- **Bright Data API Key**: Required for authentication and scraping

### 🔁 Processing Steps

1. Trigger via **n8n Form** with `SearchHere` input field
2. Use **Bright Data API** to trigger snapshots per platform
3. **Polling** status until snapshot is ready
4. Fetch structured **JSON results**
5. Extract and clean data: `title`, `price`, `url`
6. **Merge** all platform results
7. Find product with the **lowest price**
8. Generate **promo message** via AI (Claude/Anthropic)
9. Output clean product details and formatted message

### 📤 Output

- 🛍️ `title`: Product Title  
- 💰 `price`: Final Price  
- 🔗 `url`: Product URL  
- ✉️ `message`: AI-generated Telegram alert  

---

## 🚀 Setup Instructions

### 1. Import Workflow

- Open **n8n**
- Go to **Workflows > + Add Workflow**
- Import the provided JSON file

### 2. Configure Bright Data

- Go to **Credentials > Bright Data API**
- Add your credentials
- Ensure each platform’s `dataset_id` includes fields: `title`, `price`, `url`

### 3. Enable Keyword Trigger

- Use the included **Form Trigger** node
- Form Input: `SearchHere`

### 4. Set Up AI & Telegram

- Modify the **AI Prompt Node** (adjust tone/language if needed)
- Add **Telegram Integration** or webhook for sending messages

---

## 📖 Usage Guide

1. Trigger the form with a product keyword, e.g., `iPhone 15`
2. Wait for the workflow to:
   - Scrape all platforms
   - Find the lowest price
   - Generate a message like:

   > 🔥 Deal Alert: Get the iPhone 15 for just ₹74,999! Limited stock—Check it out: [link]

3. View final results in the **Output Node**

---

## 🔧 Customization Options

| Feature               | How to Modify                                |
|-----------------------|----------------------------------------------|
| ➕ Add More Marketplaces | Duplicate an HTTP Request node and update `dataset_id` |
| 💰 Price Comparison     | Edit `Code1` node to switch to highest price or add filters |
| 💬 Message Tone         | Customize the **AI prompt** for style, tone, or language |
| 🎨 Emoji/Formatting     | Edit message generation logic or template output |

---

## 🧪 Testing & Activation

1. Add sample keywords via the **Form Trigger**
2. Manually run the workflow or use a webhook
3. Review AI-generated Telegram messages
4. Check structured output for: `title`, `price`, `url`, `message`

---

## 🚨 Troubleshooting

| Issue                 | Solution                                      |
|------------------------|-----------------------------------------------|
| No Data Returned       | Ensure keyword matches real product listings |
| Snapshot Not Ready     | Add **Wait Nodes** or increase polling delay |
| Invalid API Key        | Verify Bright Data credentials               |
| AI Errors              | Adjust prompt or validate the input format   |

---

## 📊 Use Cases

- 💰 **Affiliate Campaigns**: Promote best deals with your referral links
- 🛒 **Deal Pages**: Auto-post real-time offers
- 🧠 **Competitor Monitoring**: Track pricing across platforms
- 🔔 **Alert Bots**: Send price-drop alerts via Telegram or Slack

---

## ✅ Quick Setup Checklist

- [x] Bright Data API credentials configured  
- [x] n8n form trigger working  
- [x] AI model (Claude or similar) connected  
- [x] HTTP request nodes active and fetching data  
- [x] Output and message format verified  

---

📄 License

MIT License

MIT License

Copyright (c) 2025 
