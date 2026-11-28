# Progetto di fisica computazionale

Questo repository contiene il codice sorgente, gli esperimenti numerici e la relazione scritta per un progetto di fisica computazionale.

## Struttura del repository

```text
computational_physics_project/
├── README.md                 # Panoramica del progetto e guida al repository
├── requirements.txt          # Dipendenze Python
├── report/
│   ├── report.tex            # Codice sorgente LaTeX della relazione
│   └── figures/              # Grafici e immagini inclusi nella relazione
└── simulation/
    ├── main.py               # Punto di ingresso per avviare le simulazioni
    ├── data/                 # Dati in ingresso e risultati generati dalle simulazioni
    ├── notebook/
    │   └── analysis.ipynb    # Analisi interattiva e visualizzazione
    └── src/
        ├── kernels.py        # Kernel computazionali e routine numeriche
        └── model.py          # Modello fisico e definizioni della simulazione
```

## Descrizione delle directory

- **`report/`** contiene la relazione LaTeX e tutte le figure utilizzate.
- **`simulation/main.py`** è il programma principale per avviare il flusso della simulazione.
- **`simulation/src/`** contiene moduli Python riutilizzabili, separati dal punto di ingresso della simulazione:
  - `kernels.py` definisce le operazioni numeriche o computazionali a basso livello.
  - `model.py` definisce il modello fisico e i calcoli associati.
- **`simulation/notebook/`** contiene notebook per l'analisi esplorativa e la visualizzazione dei risultati.
- **`simulation/data/`** è destinata ai dataset in ingresso e ai file generati dalle simulazioni.
- **`requirements.txt`** elenca i pacchetti Python necessari al progetto.

## Configurazione

Creare e attivare un ambiente virtuale, quindi installare le dipendenze:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Avvio del progetto

Avviare il punto di ingresso della simulazione dalla radice del repository:

```bash
python simulation/main.py
```

Per effettuare un'analisi interattiva, aprire:

```text
simulation/notebook/analysis.ipynb
```