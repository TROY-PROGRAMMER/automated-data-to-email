# 📧 Automated Email Reporting System

Turn a simple **CSV file** into a **beautiful email report** — sent directly to your inbox.
Perfect for **e-commerce sellers, project managers, and small businesses** who want daily/weekly reports without manual work.

---

## 🌟 What this system does

* ✅ **One-click run** — just double-click `run_all.bat`
* ✅ **CSV → HTML → Email** — your data becomes a formatted email report
* ✅ **Safe fallback** — if sending fails, a local HTML backup is created
* ✅ **Custom templates** — easy to switch email styles
* ✅ **Automation-ready** — can be scheduled on a server or Render/Heroku
* ✅ **Well tested** — unit tests included for reliability

---

## 📂 Project structure (simple view)

```
automated-email-system/
├── app/                 # Core logic
│   ├── data/            # Data loader
│   ├── email/           # Email sender & template renderer
├── templates/           # HTML email templates
├── sample_data/         # Example CSV
├── tests/               # Automated tests
├── run_all.bat          # One-click execution script
├── run_email.py         # Main entry point
├── .env                 # Configuration (email accounts, API keys)
```

---

## 🚀 How to use (client steps)

1. **Install dependencies (first time only)**

   ```bash
   pip install -r requirements.txt
   ```

2. **Set your email accounts**

   * Open `.env`
   * Fill in:

     * **Sender Gmail account**
     * **Receiver Gmail account**
     * **Gmail API credentials** (we guide you step by step)

3. **Run the workflow**

   * Double-click `run_all.bat`
   * The pipeline will:

     * Load CSV data
     * Render HTML template
     * Send the email report
     * Save a backup if anything goes wrong

---

## 📬 Example email output

**Subject:** Weekly Report
**Body:** (formatted as a clean HTML table)

```
Product Name   | Price | Stock | Rating
USB Charger    | 12.99 | 8     | 4.5
Headphones     | 89.99 | 25    | 4.2
Webcam         | 49.99 | 2     | 4.7
```

(This shows up as a styled HTML email in Gmail/Outlook)

---

## 🧪 Quality assurance

* Missing input file? → clear error message
* Email sending fails? → auto-save HTML file locally
* Full **test coverage** to ensure stability

Run tests:

```bash
run_tests.bat
```

---

## 🎯 Why it’s great for you

* **No technical skills needed** → just double-click to get reports
* **Complete package** → documentation, scripts, and templates included
* **Easy to extend** → works with other APIs or data sources if needed
* **Client-ready** → designed for smooth hand-off on Upwork

---

## 📄 License

MIT License – free to use and adapt.
