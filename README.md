# FRAUSHIELD
 
**An early warning anomaly detection system for mobile money fraud targeting rural women in Kenya.**
 
BSc Data Science and Analytics final research project, United States International University-Africa (USIU-Africa), 2026.
Author: Leona Wanjiru Kamau. ISERC approval: USIU-A/ISERC/US12265-2026 (14 Dec 2026 to 14 Dec 2027).
 
## What this project does
 
Rural mobile money users often have patchy connectivity, so a fraud detector that depends on a central server stops working when the network drops. FRAUSHIELD has two parts:
 
1. **FEAD-IF (Federated Edge Anomaly Detection with Isolation Forest).** Each of 8 nodes trains a 100-tree Isolation Forest on its own transactions. Nodes send trees, not raw records, in delayed batches when they reconnect. The combined 200-tree forest scores transactions, and the top 2% raise an alert.
2. **CEI (Counterfactual Explanation Engine for IVR).** For each alert, it finds the smallest change to actionable features (balance ratio, hour, minutes since last transaction, transaction velocity) that would make the transaction look normal. It turns this into a short Swahili voice script in IVR XML.
 
## Data
 
Safaricom and Airtel do not release customer data, so this study uses a **synthetic dataset** (134,100 transactions, 8 nodes, 30 days, 1.55% fraud) built in the Safaricom Daraja payload format, with injected randomness (feature noise, flipped recipient flags, 10% unreported fraud). No real customer data or human participants were used. Results show how the method behaves; they are not evidence of performance on real M-Pesa traffic. See Appendix D (datasheet) of the report.
 
## Main results (synthetic data, test period days 25 to 29)
 
| Setting | FEAD-IF AUPRC | Centralized AUPRC |
|---|---|---|
| Healthy network | 0.58 (95% CI 0.53 to 0.63) | 0.60 |
| 60% connectivity loss | 0.51 | 0.23 |
 
- Recall 64% at a 1.2% false-alarm rate (healthy network).
- CEI counterfactual validity 74%.
- Payload per node 38 KB vs 321 KB of raw data; scoring 5.7 ms per transaction.
 
## Repository contents
 
```
FRAUSHIELD/
├── README.md
├── FRAUSHIELD_Implementation.ipynb   # the full implementation (run top to bottom)
├── report/
│   └── FRAUSHIELD_Final_Project_Report.docx
├── results/    
|   ├── daraja_synthetic_raw.csv      
│   ├── results.json                  # every number used in the report
│   └── fig_*.png                     # figures
├── LICENSE
└── .gitignore
```
 
## How to run
 
**Notebook (Google Colab or Jupyter, Python 3.10+)**
1. Open `FRAUSHIELD_Implementation.ipynb`.
2. Run Section 1 to install and import packages.
3. For the Daraja step (Section 2), create a sandbox app at https://developer.safaricom.co.ke and paste your own consumer key, consumer secret and passkey into the credentials cell. **Never commit them.** Clear the cell before pushing.
4. Run the remaining cells in order. Everything outside the Daraja step runs without credentials, and the random seeds are set.
 
The Daraja sandbox only returns acknowledgements. It is used to check that the synthetic payloads are in the correct format (50 of 50 STK Push requests accepted in my run), not to supply data.
 
**Dashboard**
```
cd dashboard
pip install -r requirements.txt
python -m streamlit run app.py
```
 
## Limitations
 
- Synthetic data: the next step is a test on real, anonymized data with an agreement from a provider.
- Counterfactual validity is 74% (lowest for rapid-drain fraud at 62%).
- The privacy benefit of sharing trees instead of records has not been tested for information leakage.
- The Swahili scripts were generated with templates and need review by a native speaker before any real use. The demo voice is computer-generated and robotic.
 
## Use of AI tools
 
I used Claude (Anthropic) as an AI assistant during this project. The exact tasks are recorded honestly in Appendix G (AI-use log) of the report. I am responsible for the final content.
 
## Citation
 
Kamau, L. W. (2026). *FRAUSHIELD: An early warning anomaly detection system for mobile money fraud targeting rural women in Kenya* [BSc research project]. USIU-Africa.
 
## License
 
Code: MIT (see `LICENSE`). The report is shared for academic assessment.
