# Pakistan Digital E-Commerce Analysis

A data analytics and data engineering project analyzing digital access, Internet usage, online purchasing, digital payments, and e-commerce behavior in Pakistan.

The project uses Pakistan's ICT survey data as its primary dataset and progressively transforms the raw survey data into an analysis-ready dataset. Additional external and web-scraped data will later be incorporated to provide broader context around Pakistan's digital commerce ecosystem.

---

## 📌 Project Overview

Pakistan's e-commerce ecosystem has grown alongside increasing Internet access, smartphone adoption, digital financial services, and online purchasing.

However, access to technology does not necessarily translate into participation in e-commerce.

This project investigates the relationship between:

- Internet access and usage
- Digital skills
- Internet access methods and locations
- Online purchasing behavior
- Online selling
- Digital payments
- Delivery methods
- Barriers to online purchasing
- Reasons for not using the Internet
- Bank and digital account access
- Geographic and urban/rural differences

The goal is to transform raw survey data into a reliable analytical dataset and use it to answer meaningful questions about Pakistan's digital and e-commerce landscape.

---

## 🎯 Project Objectives

The project aims to:

1. Understand Pakistan's digital access and Internet usage patterns.
2. Analyze participation in online purchasing and selling.
3. Investigate digital payment and delivery behavior.
4. Identify barriers preventing people from participating in online commerce.
5. Analyze differences across provinces and urban/rural regions.
6. Examine relationships between digital skills, Internet access, financial access, and e-commerce participation.
7. Integrate additional external and web-scraped datasets for broader analysis.
8. Build a reproducible data pipeline from raw data to final analysis.
9. Store structured analytical data in PostgreSQL.
10. Explore scalable data-processing technologies such as Apache Spark where appropriate.

---

## 📊 Primary Dataset

The primary dataset is Pakistan's ICT survey data in SPSS format.

Current source file:

```text
data/raw/digital_access/SPSS data/sec 02C_ICT.sav
