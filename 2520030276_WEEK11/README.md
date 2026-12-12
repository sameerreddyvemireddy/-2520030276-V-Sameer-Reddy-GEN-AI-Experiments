# Experiment 11 — Temperature, Top-k and Top-p Sampling

A small FastAPI web demo and evaluation script for comparing text-generation sampling
strategies with the Qwen2.5-0.5B-Instruct model.

## Requirements

- Python 3.10, 3.11, or 3.12 (Python 3.12 recommended; do not use Python 3.15 for this project)
- Internet connection for the first run (Hugging Face downloads the model)
- A few GB of free disk space for the model and Python packages

> The model is downloaded automatically by `transformers` on the first run. The first
> startup can take a few minutes. CPU execution works, but generation may be slower.

## Run in VS Code (macOS)

1. Extract this ZIP file. Make sure your terminal is using Python 3.12 (`python3.12 --version`).
2. Open the extracted `exp11_sampling` folder in VS Code.
3. Open **Terminal → New Terminal**.
4. Create and activate a virtual environment:

   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   ```

5. Upgrade pip and install dependencies:

   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

6. Start the web application:

   ```bash
   uvicorn app:app --host 127.0.0.1 --port 8000
   ```

7. Open this address in your browser:

   http://127.0.0.1:8000

Use the page to select a DSA question, adjust Greedy / Temperature / Top-k / Top-p,
view the next-token probability table, and generate answers using different seeds.

To stop the server, return to the terminal and press **Control + C**.

## Run the evaluation sweep

Keep the virtual environment activated, then run:

```bash
python sweep.py
```

For a shorter test run:

```bash
python sweep.py --quick
```

The sweep creates/updates:

- `sweep_raw.csv` — generated answers and automatic labels
- `sweep_summary.csv` — label counts, pass rate, and average answer length
- `pass_rate.png` — pass-rate comparison chart

## Review labels

After optionally filling the `reviewed_label` column in `sweep_raw.csv`, run:

```bash
python review.py
```

## Push to GitHub

From the project folder:

```bash
git init
git add .
git commit -m "Add Experiment 11 sampling demo"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the remote URL with your own GitHub repository URL. If the repository already has
a remote, check it first with `git remote -v` rather than adding it again.

## Notes

- Do not upload `.venv/`, model cache files, or Python cache files to GitHub.
- The model weights are not included in this ZIP; `transformers` downloads them on demand.
- The automatic answer labels are simple heuristic checks, not a substitute for human review.
