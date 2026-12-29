# Predictra

Predictive maintenance for factory machines. You give it a CSV of sensor readings, it learns what normal looks like for that machine, and it flags readings that don't fit.

Built at SpurHacks 2025 by Daniel Ganjali, Arjan Waraich, Justin Rui and Emerson Ni.

[Landing page](https://predictra-kappa.vercel.app)

## What's in this repo

- `backend/models/`: the Python models. Autoencoders learn to reconstruct normal sensor data, and a high reconstruction error marks an anomaly. There is a dense version (`simple_trainer.py`) and two LSTM versions (`anomaly.py`, `trainer.py`).
- `frontend/`: the React landing page and waitlist form.
- `backend/routes/`: what's left of the original API. It is switched off in this version.

The hackathon build also had a full dashboard with accounts, CSV upload, live training progress, and health and remaining-life estimates. We took it out when the site became a landing page. [Browse the last version that had it](https://github.com/dganjali/Predictra/tree/074667c9ccc63fca011598d7ccb2c9670dea5b2c).

## Run the landing page

```bash
cd frontend
npm install
npm run dev
```

## Train a model

TensorFlow 2.15 needs Python 3.9 to 3.11.

```bash
pip install -r backend/requirements-ml.txt
python backend/models/simple_trainer.py <user_id> <machine_id> <path/to/data.csv>
```

The two IDs can be any text. They only decide which folder the model is saved in.

## Built with

Python, TensorFlow, scikit-learn, React, Vite, Tailwind CSS
