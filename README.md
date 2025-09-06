# Playin' with agents

This README explains how to create a working Python environment and install packages listed in `requirements.txt`.

Prerequisites
- Python 3.8+ installed and on PATH.
- `requirements.txt` exists in the project root.

Quick steps (Windows, macOS, Linux)
1. Open a terminal in the project root:
   - Windows Explorer: Shift + Right-click → "Open PowerShell window here" (or use cmd).

2. Create a virtual environment (recommended name: `.venv`):
```bash
python -m venv .venv
```

3. Activate the virtual environment:
- PowerShell (Windows):
```powershell
.\.venv\Scripts\Activate.ps1
```
- Command Prompt (Windows):
```cmd
.\.venv\Scripts\activate.bat
```
- macOS / Linux:
```bash
source .venv/bin/activate
```

4. (Optional) Upgrade pip:
```bash
python -m pip install --upgrade pip
```

5. Install requirements:
```bash
pip install -r requirements.txt
```

6. Verify installed packages:
```bash
pip list
```

7. When finished, deactivate:
```bash
deactivate
```

Notes and troubleshooting
- If you see permission errors on Linux/macOS, try `python -m pip install --upgrade pip` then `pip install -r requirements.txt` again, or use a virtualenv as above to avoid sudo.
- If multiple Python versions exist, use the desired interpreter explicitly (e.g., `python3`).
- For conda users: create and activate a conda env, then `pip install -r requirements.txt` or use `conda install --file requirements.txt` where appropriate.

That's all — create the venv, activate it, then run `pip install -r requirements.txt`.
