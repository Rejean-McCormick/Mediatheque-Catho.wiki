# Getting Started

[Home](Home)

## Requirements

Use a Windows workspace with PowerShell 7, the existing shared engine, its configured Python environment (Python 3.12 was used in qualification), and an initialized Catholic instance. The qualified corpus requires the locally acquired text objects, Latin SQLite index, lexical bank, calibration and TEI receipts. The repository alone does not supply these data. Do not infer that cloning the code recreates the qualified corpus.

Example workspace (adjust paths to your installation):

```text
workspace/
  mediatheque/
  mediatheque-catho/
corpus-workspace/
  Corpus_Catholicum/
```

The instance's `textometry.instance.toml` must point at the real corpus root. Keep the existing instance configuration and protected data unchanged when upgrading an already qualified installation.

## Launch an existing installation

```powershell
$Root = 'C:\mycode\kOA_Mediatheque' # Example workspace
Set-Location "$Root\mediatheque-catho"
.\Start.ps1
```

Open `http://127.0.0.1:8501` (or the local URL reported by the launcher). Select **Textometrie**. The current interface uses French labels. The corpus is used locally for authorized non-commercial research.

If a trusted local PowerShell script is blocked, review it first; a process-scoped execution policy change may be used without changing permanent machine policy. Do not initialize the populated instance or run the compiler as a launch step.

## Code release and preflight

The cumulative `KatholiK_Mediatheque_Textometry_v1.0.zip` release package supplements an existing compatible engine. It contains `Install-Textometry-v10.py`, `Install-Docs.py`, `Validate-Textometry-v10.py`, application files and a hash manifest. It does not contain a complete fresh corpus build or a full copy of the engine. Stop only the Médiathèque Streamlit process before replacing application files. The installer checks known hashes, preserves local configuration and backs up replaced files.

For a read-only check after installation:

```powershell
$Root = 'C:\mycode\kOA_Mediatheque'
$Engine = "$Root\mediatheque"
$Instance = "$Root\mediatheque-catho"
$Python = "$Engine\.venv\Scripts\python.exe"
Set-Location $Engine
& $Python .\tests\python\verify_textometry_instance.py --instance $Instance
```

See [Validation and Performance](Validation-and-Performance) for qualification and [Data Rights and Maintenance](Data-Rights-and-Maintenance) before acquiring or sharing any data.
