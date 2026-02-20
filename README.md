# 🕵️‍♂️ Sherlock-AI: Autonomous B2B Due Diligence
**"They can't catch you if you've already automated everything."** Built for the *Accomplish: Automate Me If You Can* Hackathon.

![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Local-blue?style=for-the-badge&logo=postgresql)
![Accomplish](https://img.shields.io/badge/Accomplish-AI_Agent-orange?style=for-the-badge)

Sherlock-AI is an autonomous, locally-run investigation bot that protects Indian SMEs from B2B vendor fraud and fake GST invoice scams. 

---

## 🧠 The Architecture & Product Breakdown

* **The Problem:** Indian B2B market mein roz hazaaron fake GST invoice aur shell company scams hote hain. SME owners ke paas naye vendors ki credibility (MCA/GST status, news red flags) manually verify karne ka time nahi hota, aur enterprise APIs bahut expensive hain.
* **The Solution:** A Next.js dashboard where users queue a vendor's Name/GSTIN. A local Accomplish AI agent reads this queue, autonomously browses the web (aggregators like ZaubaCorp/Tofler and Google News), analyzes the data, and generates a formatted PDF "Risk Dossier" directly on the desktop.
* **USP (Unique Selling Point):** **Zero API Costs & Local Privacy.** It bypasses government CAPTCHA walls by smartly scraping third-party aggregators. Since it runs via Accomplish locally, your vendor list never leaks to the cloud.
* **MVP Features:** * 🎯 **Target Input UI:** Clean Next.js dashboard to queue investigations.
  * 🗄️ **Database Queue:** PostgreSQL tracking pending and completed checks.
  * 🤖 **Autonomous Web Scraping:** Accomplish browser automation to gather public intelligence.
  * 📄 **FBI-Style Dossier:** Automated PDF generation with a definitive Risk Score.
* **Tech Stack:** * **Frontend & API:** Next.js 15 (App Router)
  * **Database:** PostgreSQL (to store `sherlock_logs` with status)
  * **Agent Execution:** Accomplish.ai (Browser Automation & Document Generation) + Node.js (Local watcher script)

---

## 🛠️ Feasibility Check
**100% Feasible for a Solo Developer.** By decoupling the web app (Next.js/Postgres) from the local execution agent (Accomplish), we avoid complex headless CLI integrations. Next.js writes to the DB, Accomplish reads and executes the workflow visually, making it a robust and highly demonstrable hackathon project.

---

## 🚀 How It Works (The "Magic" Flow)
1. **Queue:** User enters "ScamCo Pvt Ltd" into the Next.js web app.
2. **Database:** The request is saved to the local PostgreSQL database as `PENDING`.
3. **Investigation:** Accomplish reads the database, opens the browser, searches for `"ScamCo Pvt Ltd reviews fraud"`, and scrapes top aggregator results.
4. **Verdict:** Accomplish generates a `ScamCo_Dossier.pdf` with a 🔴 High-Risk or 🟢 Cleared status and updates the database.

---

## 💻 Local Setup Instructions

### 1. Web Dashboard (Next.js & DB)
```bash
git clone [https://github.com/yourusername/sherlock-ai-diligence.git](https://github.com/yourusername/sherlock-ai-diligence.git)
cd sherlock-ai-diligence
npm install
