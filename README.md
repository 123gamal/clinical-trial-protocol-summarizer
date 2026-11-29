# Clinical Trial Protocol Summarizer

![Python](https://img.shields.io/badge/Python-3-blue) ![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B)

A Streamlit application for finding clinical studies on ClinicalTrials.gov and turning a selected record into a concise, structured summary with an OpenAI model. It helps users review study design, participants, interventions, and outcome measures from publicly available trial records.

## Features

- Search trial records by disease, condition, title, or keyword.
- Browse matching studies and select a record by its NCT identifier.
- Fetch study information from the ClinicalTrials.gov API.
- Generate an LLM summary of the selected study.

## Tech stack

Python, Streamlit, Requests, OpenAI API, and python-dotenv.

## Setup

Use Python 3.9 or newer:

```bash
python -m venv .venv
# Activate the environment, then:

![Python](https://img.shields.io/badge/Python-3-blue) ![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B)
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and add your OpenAI API key. The `.env` file is ignored by Git.

## Usage

```bash
streamlit run app.py
```

Enter a keyword, select a returned study, and request a summary. An internet connection and a valid OpenAI API key are required for summarization.

## Screenshots

<!-- Add an application screenshot here when available. -->

## Limitations

Summaries are generated from public study record text and may omit context. They are not medical advice and should not replace the official record or professional review.


## Author

123gamal


