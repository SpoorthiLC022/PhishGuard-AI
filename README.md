# PhishGuard AI — Phishing Website Detection

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.6.1-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-DataFrame-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)

PhishGuard AI is a Python and Streamlit machine-learning web application that inspects user-submitted URLs, extracts URL-based feature vectors, and classifies websites as **Legitimate** or **Phishing** using a pre-trained Scikit-learn model (`phishing_model.pkl`).

---

## Project Overview

Phishing attacks often rely on deceptive URLs—such as raw IP addresses, hyphenated lookalike domains, overly long links, or misleading protocol tokens—to trick users into sharing sensitive information. PhishGuard AI provides a simple web interface where users can enter a URL and immediately run a trained classification model against a 30-feature schema without leaving the browser.

---

## Problem Statement

Manual inspection of suspicious URLs is error-prone and slow for everyday users. Lightweight, automated URL screening tools help surface common structural indicators of phishing links before a user interacts with an untrusted website.

---

## Objectives

- Provide an interactive Streamlit web interface for submitting and checking website URLs.
- Extract structured features from the submitted URL into a 30-column `pandas.DataFrame` matching the trained model schema.
- Run inference using the serialized Scikit-learn model (`phishing_model.pkl`) and present a clear classification result.

---

## Key Features

- **Interactive Web UI:** Clean Streamlit interface (`app.py`) with URL text input and one-click **Check URL** evaluation.
- **URL Feature Extraction:** Extracts structural URL signals (`having_IP_Address`, `URL_Length`, `Prefix_Suffix`, `HTTPS_token`) into a 30-feature input vector.
- **Pre-Trained ML Inference:** Loads `phishing_model.pkl` via `joblib` and classifies URLs into phishing (`-1`) or legitimate (`1` / non-`-1`) outcomes.
- **Instant Visual Feedback:** Displays clear Streamlit status banners (`st.error` for phishing detection, `st.success` for legitimate classification).

---

## Technologies Used

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Python | Core application logic and feature extraction |
| **Web Framework** | Streamlit | Interactive frontend UI |
| **Machine Learning** | Scikit-learn (`1.6.1`) | Model inference (`phishing_model.pkl`) |
| **Data Processing** | Pandas | Single-row `DataFrame` construction for inference |
| **Model Serialization** | Joblib | Loading the serialized `.pkl` model |
| **URL & Pattern Parsing** | `re`, `urllib.parse` (stdlib) | Regex IP matching and domain parsing |

---

## System Architecture

```text
+-------------------------------------------------------------------+
|                     Streamlit Web Interface                       |
|                            (app.py)                               |
|                                                                   |
|   [ URL Text Input ]  --->  [ "Check URL" Button ]                |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                   Feature Extraction (extract_features)           |
|                                                                   |
|   - having_IP_Address   - URL_Length                              |
|   - Prefix_Suffix       - HTTPS_token                             |
|   - + 26 schema-aligned placeholder features (default: 0)         |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|               Pandas DataFrame  --->  joblib.load()               |
|                                     (phishing_model.pkl)          |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                      Classification Result                        |
|        prediction[0] == -1  ->  Phishing Website Detected         |
|        otherwise            ->  Legitimate Website                |
+-------------------------------------------------------------------+
```

---

## Working Methodology & Phishing Detection Workflow

1. **Model Loading:** At startup, `app.py` loads `phishing_model.pkl` using `joblib.load("phishing_model.pkl")`.
2. **User Input:** The user enters a URL in the Streamlit text input and clicks **Check URL**.
3. **Feature Extraction (`extract_features`):**
   - `having_IP_Address`: Checks for an IPv4 pattern via regex (`1` if present, `-1` otherwise).
   - `URL_Length`: Returns `1` if length `< 54`, `0` if `54 <= length <= 75`, and `-1` if `> 75`.
   - `Prefix_Suffix`: Parses `urlparse(url).netloc` and returns `-1` if `-` appears in the domain, `1` otherwise.
   - `HTTPS_token`: Checks whether `"https"` appears in the lowercased URL (`1` if present, `-1` otherwise).
   - Populates the remaining 26 expected feature columns with `0` to match the 30-feature model input shape.
4. **Prediction:** Converts the dictionary to a `pandas.DataFrame` and calls `model.predict(feature_df)`.
5. **Result Display:** Displays a phishing warning when `prediction[0] == -1` or a legitimate status banner otherwise.

---

## Project Folder Structure

```text
PhishGuard-AI/
├── .gitignore
├── README.md
├── app.py
├── phishing_model.pkl
└── requirements.txt
```

---

## Installation & Setup Instructions

### Prerequisites
- Python 3.9+ and `pip`

### 1. Clone the Repository
```bash
git clone https://github.com/SpoorthiLC022/PhishGuard-AI.git
cd PhishGuard-AI
```

### 2. Create and Activate a Virtual Environment (Recommended)
```bash
python -m venv .venv
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

---

## How to Run the Application

Run the Streamlit app from the repository root (`PhishGuard-AI/`):

```bash
streamlit run app.py
```

Streamlit will start a local server (by default at `http://localhost:8501`).

---

## Screenshots

> *Screenshots will be added after local/cloud verification.*

- **Main URL Checker Interface:** *Placeholder*
- **Phishing / Legitimate Result Output:** *Placeholder*

---

## API Documentation

This project is a standalone Streamlit application and does not expose a separate REST API. All feature extraction and model inference run directly inside `app.py`.

---

## Dataset and Model Information

- **Model File:** `phishing_model.pkl` (serialized with Scikit-learn `1.6.1` and loaded via `joblib`).
- **Input Schema:** 30 named features matching classic URL phishing feature schemas (`having_IP_Address`, `URL_Length`, `Shortining_Service`, `having_At_Symbol`, `double_slash_redirecting`, `Prefix_Suffix`, `having_Sub_Domain`, `SSLfinal_State`, `Domain_registeration_length`, `Favicon`, `port`, `HTTPS_token`, `Request_URL`, `URL_of_Anchor`, `Links_in_tags`, `SFH`, `Submitting_to_email`, `Abnormal_URL`, `Redirect`, `on_mouseover`, `RightClick`, `popUpWidnow`, `Iframe`, `age_of_domain`, `DNSRecord`, `web_traffic`, `Page_Rank`, `Google_Index`, `Links_pointing_to_page`, `Statistical_report`).
- **Reproducibility Note:** The training dataset and model training/evaluation script are not included in this repository, so training-set metrics cannot be independently reproduced from the repository files alone.

---

## Limitations & Future Enhancements

### Current Limitations
- **Partial Feature Extraction:** Only 4 of the 30 model features (`having_IP_Address`, `URL_Length`, `Prefix_Suffix`, `HTTPS_token`) are dynamically computed from the input URL; the remaining 26 features default to `0`.
- **Input Validation:** Empty inputs or URLs without a scheme (e.g., `example.com` without `https://`) are not currently validated or normalized before `urlparse(url).netloc`.
- **Model Caching:** `joblib.load("phishing_model.pkl")` runs at module level without `@st.cache_resource`.
- **No Training Pipeline in Repo:** Training script and dataset evaluation artifacts are not tracked in the repository.

### Planned Enhancements
- Compute additional lexical and host-based features (`having_At_Symbol`, `Shortining_Service`, `having_Sub_Domain`, `double_slash_redirecting`, `port`, `SSLfinal_State`, `DNSRecord`).
- Add URL validation and automatic scheme normalization before feature extraction.
- Cache the loaded model with `@st.cache_resource` and add prediction confidence/probability display (`predict_proba`) where supported.
- Include the model training and evaluation notebook/script for full reproducibility.

---

## Author

- **Spoorthi L C**
- **GitHub:** [https://github.com/SpoorthiLC022](https://github.com/SpoorthiLC022)
- **Repository:** [https://github.com/SpoorthiLC022/PhishGuard-AI](https://github.com/SpoorthiLC022/PhishGuard-AI)
