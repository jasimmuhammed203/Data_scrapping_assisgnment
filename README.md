# Smartphone Finance Company Data Enrichment

## Project Overview
This project is an **AI-driven system** designed to automatically enrich missing fields in a dataset of companies using publicly available information. The pipeline leverages **web scraping, Large Language Models (LLMs), Named Entity Recognition (NER), and pattern-based parsing** to convert unstructured data into structured attributes.  

The system extracts company details like:

- Headquarters city
- Founded year
- Employee count
- Annual revenue (USD)
- Business model
- Financing types
- Credit requirements
- Average interest rate
- Maximum financing amount (USD)
- Average term (months)  

This pipeline was developed as part of an internship selection task and demonstrates a robust approach to **automated data enrichment**.

---

## System Architecture
The pipeline is modular with the following components:

1. **Data Ingestion**: Load CSV files containing company information, including missing fields.  
2. **Data Source Identification**: Identify reliable sources, primarily company websites.  
3. **Web Scraping**: Use `requests` and `BeautifulSoup` to extract clean text from websites.  
4. **AI Extraction**: Use Google Generative AI (`gemini-2.5-flash`) to convert text into structured JSON data.  
5. **Validation & Enrichment**: Apply rules and defaults for missing or inconsistent values; normalize fields for consistency.  
6. **Data Storage**: Save enriched data in CSV or database, with timestamps.  
7. **Automation**: Include delays, logging, and error handling for smooth execution.

---

## AI Extraction Approach
The extraction pipeline combines multiple techniques:

1. **Large Language Models (LLMs)**:  
   - Understand unstructured company descriptions.  
   - Extract nuanced fields like `business_model` and `credit_requirements`.  
   - Outputs structured JSON for direct storage.  

2. **Named Entity Recognition (NER)**:  
   - Identify entities like locations, dates, and quantities.  
   - Example: `headquarters_city` → Geopolitical entity, `founded_year` → Date.  

3. **Pattern-Based Parsing**:  
   - Handle predictable numeric or formatted fields using regex and rules.  

4. **Hybrid Approach**:  
   - Combines LLM, NER, and patterns for robust extraction.  
   - Ensures minimal missing or incorrect values.

---

## Confidence & Quality
- **Validation Rules**: Ensure fields follow expected formats and ranges.  
- **Normalization**: Standardize numeric and text fields.  
- **Cross-Source Verification**: Optional checks increase reliability.  
- **Human-in-the-Loop**: Flag low-confidence outputs for review.  
- **Logging**: Capture failed API calls and scraping errors.

---

## Schema Materialization
- Validate and normalize extracted fields.  
- Enforce consistent data types and units.  
- Store enriched data in CSV or databases with timestamps.  
- Maintain audit logs for traceability.

---

## Scalability & Ethics
- **Scalability**: Parallelize scraping and AI calls; use cloud storage; cache results; deduplicate entries.  
- **Data Integrity**: Version datasets; log changes; validate fields.  
- **Ethics & Compliance**: Respect robots.txt rules, avoid personal data, comply with GDPR/CCPA, human review for low-confidence outputs.  

---

## Setup Instructions
1. Clone the repository:

```bash
git clone <your-repo-url>
cd smartphone_finance_enrichment
