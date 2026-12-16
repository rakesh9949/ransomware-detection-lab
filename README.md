# Ransomware Detection Lab

**A sandboxed ransomware attack-and-defense lab: simulate an infection, then catch it with SHA-256 file-integrity monitoring and contain it with automated quarantine.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![cryptography](https://img.shields.io/badge/cryptography-Fernet-555?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Ubuntu%20VM-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success?style=flat-square)

> **For education only.** Run this only inside an isolated virtual machine on a throwaway `critical/` folder. Never point it at real data.

---

## Problem → Solution → Results

**Problem.** Ransomware does its damage in minutes, and teams that watch for file changes without a baseline find out too late. To learn defense, you need to see the full kill chain end to end: delivery, encryption, detection, and response.

**Solution.** A self-contained lab that plays both sides:
- **Red side:** a fake "security update" that silently runs a Fernet encryption payload over a target folder (and a decryptor to recover).
- **Blue side:** a SHA-256 baseline of every file, a monitor that flags modified, added, or deleted files and writes alerts to a log, and a mitigation step that moves the affected files into quarantine.

**Results.**
- Showed the complete lifecycle: infection → encryption → detection → containment → recovery
- File changes in the monitored folder are caught by comparing hashes against the saved baseline (`baseline_hashes.json`)
- Suspicious files are isolated automatically, and the original data can be restored with the saved key

---

## Architecture

```mermaid
flowchart LR
    subgraph Attack["Attack simulation"]
        A[SecurityUpdate.py<br/>fake update] --> B[encrypt.py<br/>Fernet encryption]
        B --> C[(critical/<br/>target files)]
    end
    subgraph Defense["Detection & response"]
        D[monitor_files_1.py<br/>SHA-256 baseline] --> E[(baseline_hashes.json)]
        C --> F[detected_files.py<br/>compare vs baseline]
        E --> F
        F --> G[(alerts.log)]
        F --> H[mitigation.py<br/>quarantine]
    end
    H --> I[decrypt.py<br/>recovery with key]
```

---

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3 |
| Encryption | `cryptography` (Fernet, symmetric AES-based) |
| Integrity checking | `hashlib` (SHA-256) |
| File operations | `os`, `shutil` |
| Environment | Isolated Ubuntu virtual machine |

---

## Setup

```bash
# Inside an isolated Ubuntu VM only
git clone https://github.com/rakesh9949/ransomware-detection-lab.git
cd ransomware-detection-lab
pip install cryptography

# The encryption script is stored as encrypt.py.save; restore its name
cp encrypt.py.save encrypt.py

# Create a throwaway target folder with sample files
mkdir -p critical/docs && echo "sample data" > critical/docs/report.txt
```

---

## Usage

Run the stages in order against the `critical/` folder:

```bash
# 1. Take a clean SHA-256 baseline of the target files
python3 monitor_files_1.py

# 2. Simulate the infection (fake update -> encryption)
python3 SecurityUpdate.py

# 3. Detect changes against the baseline (writes alerts.log)
python3 detected_files.py

# 4. Contain: move affected files to quarantine
python3 mitigation.py

# 5. Recover the original files with the saved key
python3 decrypt.py
```

---

## Screenshots / Demo

| Stage | Screenshot |
|---|---|
| Baseline created | _add screenshot_ |
| Files encrypted | _add screenshot_ |
| Alerts raised | _add screenshot_ |
| Files quarantined | _add screenshot_ |

---

## Project Structure

```
ransomware-detection-lab/
├── SecurityUpdate.py      # Simulated phishing payload ("security update")
├── encrypt.py.save        # Fernet encryption payload (rename to encrypt.py)
├── decrypt.py             # Recovers files with the saved key
├── monitor_files_1.py     # Builds the SHA-256 baseline
├── detected_files.py      # Flags modified / added / deleted files
├── mitigation.py          # Moves suspicious files to quarantine
├── baseline_hashes.json   # Saved hash baseline
├── alerts.log             # Detection alerts
└── README.md
# critical/ (not committed): throwaway target folder you create during setup
```

---

## Future Improvements

- Real-time detection with filesystem events (`watchdog`) instead of on-demand scans
- Entropy-based detection to catch encryption even when file names don't change
- Kill the offending process automatically, not just quarantine its files
- Send alerts to email or Slack, and log in SIEM format
- Docker-based sandbox for one-command, reproducible runs

---

## Authors

**Rakesh Vilasagaram**, MS Computer Science, University of North Texas
[LinkedIn](https://www.linkedin.com/in/rakesh-v-097525456/) · [Email](mailto:rakeshvilasagaram2025@gmail.com)

Team project with **Naga Tejaswi Guduru**.
