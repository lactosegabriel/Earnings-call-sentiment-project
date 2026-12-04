 Earnings call tone vs. post-earnings returns

Question: Does the tone and consensus of an earnings call predict the returns of a stock after the call? 

**Universe:** current SOXX holdings 
• Advanced Micro Devices, Inc. (AMD) (~9.18%–9.24%)
• Broadcom Inc. (AVGO) (~7.58%–8.60%)
• Micron Technology, Inc. (MU) (~7.11%–7.95%)
• NVIDIA Corporation (NVDA) (~6.61%–7.98%)
• Intel Corporation (INTC) (~6.33%–6.51%)
• Texas Instruments Incorporated (TXN) (~4.96%–5.27%)
• Analog Devices, Inc. (ADI) (~4.75%–4.96%)
• QUALCOMM Incorporated (QCOM) (~4.16%–4.66%)
• NXP Semiconductors N.V. (NXPI) (~4.35%)
• Monolithic Power Systems, Inc. (MPWR) (~4.35%)
• KLA Corporation (KLAC) (~3.88%–4.05%)
• Applied Materials, Inc. (AMAT) (~3.51%)
• Marvell Technology, Inc. (MRVL) (~3.38%–4.00%)
• Taiwan Semiconductor Manufacturing Company Limited (TSM) (~3.25%)
• Lam Research Corporation (LRCX) (~3.20%)
• SK hynix Inc. (SKHY) (~2.90%)
• Teradyne, Inc. (TER) (~2.48%)
• Microchip Technology Incorporated (MCHP) (~2.21%)
• Astera Labs, Inc. (ALAB) (~2.07%)
• ON Semiconductor Corporation (ON) (~1.80%)
• Entegris, Inc. (ENTG) (~1.52%)
• ASML Holding N.V. (ASML) (~1.40%)
• Credo Technology Group Holding Ltd (CRDO) (~1.27%)
• MACOM Technology Solutions Holdings, Inc. (MTSI) (~1.09%)
• Cerebras Systems Inc. (CBRS) (~1.07%)
We are including 
TESLA 
GOOGLE 
APPLE 
META 
ORACLE

> Status: scaffold. Fill in sections marked TODO as you complete each week of the plan.

## Pipeline

```
UniverseBuilder -> TranscriptCollector -> SentimentScorer --\
                -> PriceCollector      -> ReturnCalculator --+-> EarningsDataset -> Analyzer -> Report
```

| Class | File |
|---|---|
| UniverseBuilder | `src/earnings_sentiment/universe.py` |
| TranscriptCollector | `src/earnings_sentiment/transcripts.py` |
| PriceCollector | `src/earnings_sentiment/prices.py` |
| SentimentScorer | `src/earnings_sentiment/sentiment.py` |
| ReturnCalculator | `src/earnings_sentiment/returns.py` |
| EarningsDataset | `src/earnings_sentiment/dataset.py` |
| Analyzer | `src/earnings_sentiment/analysis.py` |
| Report | `src/earnings_sentiment/report.py` |

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest
```

## Data notes

- SOXX holdings: download the current holdings CSV from the fund provider's site and save it as `data/raw/soxl_holdings_YYYY-MM-DD.csv`. Keep the dated file in the repo for reproducibility.
- Loughran-McDonald dictionary: download from the Notre Dame SRAF site and save as `data/raw/LM_MasterDictionary.csv` (check its license terms).
- Transcripts: place text files at `data/raw/transcripts/{TICKER}_{YYYY}Q{q}.txt`. Respect each source's terms of use.

## Results

TODO: results table, charts, and an honest interpretation (including null results).

## Limitations

- Survivorship bias: today's SOXX holdings are not the historical holdings.
- Small sample and overlapping events (many chip firms report in the same weeks).
- Tone is correlated with the earnings surprise; see the controlled regression.
- Foreign listings (e.g. TSM) report at different times than US firms.
