# Financial Copilot with Gemini Vision

A Python application designed to automate multimodal financial analysis of charts, documents, and market data using the official Google GenAI SDK (`google-genai`) and **Gemini Vision** models.

# Overview

The **Financial Copilot** leverages Gemini's visual and analytical capabilities to process screenshots and extract key insights from financial charts (e.g., S&P 500, stocks, equity indices).

In a few seconds, the system:
- **Identifies the financial asset** and the displayed timeframe.
- **Extracts price and volume metrics** (Current price, Open, High, Low, 52-Week Range, Trading volume).
- **Performs trend analysis** across short, medium, and long-term horizons (identifying bullish, bearish, or consolidation phases).
- **Provides analytical recommendations** on macro data and technical indicators (RSI, VIX, FED interest rate decisions).

# Tech Stack & Requirements

- **Language:** Python 3.10+
- **Python Libraries:**
  - `google-genai` (Official Google GenAI SDK)
  - `Pillow` (PIL for image processing)
  - `google.colab` (for secure API key management via `userdata`)
- **AI Model:** `gemini-3.5-flash`

# Setup & Execution

### 1. Prerequisites and API Key
Ensure you have a Google Gemini API Key. In Google Colab, store your key under **Secrets** (the key icon in the left sidebar) named `Gemini_API_Key_2` (or update the key name in the script).

### 2. Install Dependencies
Run the following command inside your notebook cell to install the required SDK:

```bash
pip install google-genai pillow
