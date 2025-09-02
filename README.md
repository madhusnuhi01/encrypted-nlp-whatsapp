# Encrypted NLP on WhatsApp Messages (DistilBERT)

This project classifies **encrypted chat messages** by simulating encryption (e.g., Base64) and training a transformer-based model to predict message categories **without needing to decrypt raw content**. It demonstrates privacy-aware NLP workflows aligned with my research interests in **NLP × Encryption**.

## Highlights
- Uses **DistilBERT** for lightweight transformer-based classification.
- Pipeline includes data preprocessing, (simulated) encryption, decoding for training, and evaluation.
- Reproducible via the provided notebook.

## Getting Started
```bash
# (optional) create a virtual env
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate

pip install -r requirements.txt
python -m ipykernel install --user --name encrypted-nlp-whatsapp
```

Open the notebook in Jupyter and run all cells:

```bash
jupyter notebook Encryption_NLP.ipynb
```

## Repository Structure
```
.
├── Encryption_NLP.ipynb
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Notes
- Replace `data/` path references with your own dataset locations if needed.
- If you plan to publish code/datasets, ensure you have permission and remove private data.

## Citation
If you use or extend this code, please cite:
> Panda, M. (2025). Encrypted NLP on WhatsApp Messages.

## License
MIT
