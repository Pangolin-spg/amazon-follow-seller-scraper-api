# Amazon Follow Seller Scraper API - OpenClaw Agent Skill 🚀

<p align="center">
  <img src="https://img.shields.io/badge/OpenClaw-Skill-blue?style=for-the-badge&logo=ai" alt="OpenClaw Skill">
  <img src="https://img.shields.io/badge/Data-Extraction-success?style=for-the-badge&logo=data" alt="Data Extraction">
  <img src="https://img.shields.io/badge/Anti--Bot-Bypass-red?style=for-the-badge&logo=security" alt="Anti-Bot Bypass">
  <img src="https://img.shields.io/badge/Powered%20By-Pangolinfo-orange?style=for-the-badge" alt="Powered By Pangolinfo">
</p>

## 📖 Overview

The **Amazon Follow Seller Scraper API** is an official OpenClaw Agent Skill powered by [Pangolinfo Scrape API](https://www.pangolinfo.com/zh/scraping-api/). This tool enables your AI agents to seamlessly extract and monitor Amazon Follow Seller data at scale without dealing with IP bans, CAPTCHAs, or browser fingerprints.

Designed for AI builders, data analysts, and e-commerce operators, this skill turns your OpenClaw agent into an enterprise-grade Amazon data extraction machine.

### 🌟 Key Features

*   **🛡️ Automated Anti-Bot Bypass:** Say goodbye to Cloudflare, DataDome, and Amazon CAPTCHAs. We handle the fingerprints and proxies.
*   **🌍 Location-Specific Extraction:** Pass a `zipcode` parameter to retrieve highly accurate Follow Seller lists based on specific delivery locations (e.g., 10001 for NY).
*   **🤖 Native OpenClaw Integration:** Built explicitly for the OpenClaw agent orchestration framework. Just talk to your AI, and it fetches the data.
*   **💸 Cost-Effective:** Consumes only 1 Pangolinfo credit per successful API request. No hidden costs for proxies.

## 🚀 Installation & Setup

It takes less than a minute to empower your AI agent.

### 1. Clone the Skill
Clone this repository into your OpenClaw workspace's `skills` folder:
```bash
cd ~/.openclaw/workspace/skills/
git clone https://github.com/Pangolin-spg/amazon-follow-seller-scraper-api.git
```

### 2. Configure Your API Key
Get your enterprise-grade scraping API key from the [Pangolinfo Console](https://tool.pangolinfo.com/). Set it in your environment:
```bash
export PANGOLINFO_API_KEY="your_api_token_here"
```
*(Alternatively, you can let your OpenClaw agent save it in its `TOOLS.md` or `MEMORY.md`.)*

## 💡 How to Use (Prompt Examples)

Once installed, simply command your OpenClaw agent in natural language (English or Chinese):

*   👉 *"Get the Follow Seller list for Amazon ASIN B0XXXXXXXX using zipcode 10001."*
*   👉 *"帮我查一下这款亚马逊产品有没有被跟卖，ASIN是 B0XXXXXXX，邮编用 10001。"*
*   👉 *"Extract all sellers competing on this Amazon listing: https://www.amazon.com/dp/B0XXXXXXXX"*

The agent will automatically parse the ASIN, formulate the request, bypass Amazon's bot protections via Pangolinfo, and return a clean summary table of the sellers.

## 🛠️ How It Works Under the Hood

When your agent receives a request, the `SKILL.md` instructs it to call the **Pangolinfo Amazon Follow Seller API** using a secure `POST` request.

**Endpoint:** `https://api.pangolinfo.com/v1/amazon/follow-seller` *(Note: Check official docs for endpoint updates)*
**Method:** `POST`
**Payload Example:**
```json
{
  "url": "https://www.amazon.com/dp/B0XXXXXXXX",
  "bizContext": {
    "zipcode": "10001",
    "asin": "B0XXXXXXXX"
  }
}
```

## 📚 Documentation & Resources

*   [Pangolinfo Official Website](https://www.pangolinfo.com/)
*   [Pangolinfo API Documentation](https://docs.pangolinfo.com/)
*   [Amazon Reviews Scraper API](https://www.pangolinfo.com/zh/professional-amazon-reviews-scraper-api/)

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/Pangolin-spg/amazon-follow-seller-scraper-api/issues).

---
*Empower your AI with the world's most robust data extraction infrastructure.* 🦐🔥
