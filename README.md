# Scraper

Quick setup and run commands (PowerShell on Windows):

Create and activate virtual env:

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

Run scraper:

```powershell
python scraper.py
```

Run tests (after `books_data.csv` is created):

```powershell
python test.py
```

If you prefer system installs (no venv):

```powershell
pip install --user -r requirements.txt
python scraper.py
python test.py
```
