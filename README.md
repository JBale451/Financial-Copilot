# Financial Copilot with Gemini Vision

A Python application designed to automate multimodal financial analysis of charts, documents and market data using the official Google GenAI SDK (`google-genai`) and **Gemini Vision** models.

## Overview

The **Financial Copilot** processes screenshots and extracts key insights from financial charts (for example S&P 500, stocks and equity indices). In a few seconds, the system:

- identifies the financial asset and displayed timeframe;
- extracts price and volume metrics (current price, open, high, low, 52-week range and trading volume);
- analyses short-, medium- and long-term trends, identifying bullish, bearish or consolidation phases;
- summarises relevant macro and technical indicators such as RSI, VIX and Federal Reserve rate decisions.

## Example output

For a chart screenshot, the notebook returns a structured summary covering the asset, timeframe, key price levels, trend direction, notable indicators and points requiring further analysis. The output is designed to support research and learning, not to replace independent investment judgement.

## Tech stack

- Python 3.10+
- `google-genai` (official Google GenAI SDK)
- `Pillow` for image processing
- Google Colab secrets for API-key management

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
```

Store your Gemini API key in Google Colab Secrets as `Gemini_API_Key_2`, or update the key name in the notebook. Then open `financial_copilot_gemini.ipynb` and run the cells in order.

## Limitations

- Results depend on image quality and on the information visible in the screenshot.
- Market data extracted from an image may be incomplete or outdated.
- Model outputs can contain errors and should be checked against primary sources.

## Disclaimer

This project is for research and educational purposes only. It does not provide investment advice or personal recommendations.
