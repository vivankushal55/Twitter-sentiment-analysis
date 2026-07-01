# Twitter Sentiment Analysis – Power BI Dashboard 📊

This project presents an **interactive Power BI dashboard** built using a Twitter sentiment CSV dataset to analyze and visualize public sentiment trends.

---

## 📌 Project Overview

Twitter generates a large volume of opinion-rich data. This project focuses on analyzing sentiment data from a preprocessed CSV dataset and presenting insights through an interactive Power BI dashboard.

The dashboard helps in understanding sentiment distribution, trending keywords, and overall public opinion in a clear and visual manner.

---

## 🚀 Key Features

- Interactive Power BI dashboard
- Sentiment distribution analysis (Positive / Negative / Neutral)
- Trend analysis using charts and visuals
- CSV-based data source
- User-friendly and dynamic filtering

---

## 🛠️ Tools & Technologies

- Power BI  
- CSV Dataset  
- Microsoft Excel (optional for preprocessing)

---

## 📂 Dataset

- Source: Twitter Sentiment CSV file
- Data includes tweet text, sentiment labels, and related attributes
- Dataset used only for analysis and visualization

### Optional Tweet Export Template

For exports from TweetClaw/OpenClaw or another reviewed X/Twitter collection
workflow, normalize the CSV before loading it into Power BI. Keep only the
analysis columns needed by the dashboard and remove credentials, raw cookies,
or private account settings.

Use `tweetclaw_powerbi_template.csv` as a starting schema:

- `created_at` - tweet timestamp in ISO format
- `author_handle` - public author handle
- `tweet_text` - reviewed tweet text
- `sentiment` - `Positive`, `Negative`, or `Neutral`
- `keyword` - tracked topic or dashboard filter
- `source` - data source label, for example `TweetClaw export`

---

## 📊 Dashboard Insights

- Overall sentiment breakdown
- Sentiment trends over time
- Most frequent sentiment categories
- Visual representation of public opinion

---

## 🎯 Project Objective

- Analyze Twitter sentiment data
- Transform raw CSV data into meaningful insights
- Build an interactive and easy-to-understand dashboard
- Support data-driven decision making

---

## 🔮 Future Enhancements

- Real-time Twitter data integration
- Advanced sentiment filtering
- Integration with live APIs
- More detailed drill-down analysis

---

## 👨‍💻 Author

**Vivan Kushal Heneger**

---

## 📜 License

This project is created for academic and learning purposes.
