# 📊 Netflix 2023 User Data Analysis

The goal is to uncover insights into content release patterns, user viewing behavior, and popular genres while demonstrating skills in **data cleaning, analysis, and visualization using Python**.

---

## 📌 Motivation
Streaming platforms like Netflix generate huge amounts of data every year.  
Analyzing this data helps uncover **business strategies, audience behavior, and content preferences**.  
This project showcases my ability to work with real-world datasets, extract insights, and present them with clear visualizations.

---

## 🚀 Features
- Data cleaning and preprocessing
- Analysis of release patterns by **day of the week** and **month**
- Genre-level breakdown of content and viewership
- Visualization of total viewing hours distribution
- Identification of **top-performing genres** and **most popular release days**

---

## 🛠️ Tech Stack
- **Python** (Pandas, NumPy)
- **Visualization:** Plotly
- **Environment:** Jupyter Notebook

---

## 📊 Key Insights
Here are some of the findings from the analysis:

- 📅 **Fridays** had the highest number of new content releases in 2023.  
- 🎭 **Drama and Thriller** dominated user viewing hours.  
- ⏰ Weekend releases tended to perform better in terms of engagement.  

---

## 📷 Visualizations
Here are a few sample plots (exported from the notebook):

<p align="center">
  <img src="images/total_viewership_hours_by_content_type.png" alt="Content Type" width="500"/>
</p>
The visualization indiacates that shows dominate the total viership hours on Netflix over movies. This could be indication that Netflix's content strategy leans heavily towards shows.

<p align="center">
  <img src="images/total_viewership_hours_by_language.png" alt="Language" width="500"/>
</p>
This visualization clearly indicates that English is the preferred language by the viewers, followed by Korean.

<p align="center">
  <img src="images/total_viewership_hours_by_release_month.png" alt="Release Day Distribution" width="500"/>
</p>
The graph depicts a significant increase in audience engangment during June and December, i.e. during summer and winter breaks for most educational instituions. This indicates that Netflix specifically targets these periods.

---
## A Simple Dashboard View

<p align="center">
  <img src="images/Dashboard.png" width="600"/>
</p>

---

## ⚙️ Installation & Usage
To run this project locally:

```bash
# Clone repository
git clone https://github.com/AryanDatla/Netflix-Content-Case-Study.git
cd Netflix-Content-Case-Study

# Open Jupyter Notebook
jupyter notebook notebooks/study.ipynb
