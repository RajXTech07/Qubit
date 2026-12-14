# ⚛️ 2-Qubit Quantum AND Gate (2-Input Quantum Multiplier)

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.10%20--%203.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10-3.12" />
  <img src="https://img.shields.io/badge/Qiskit-Quantum%20Computing-6929C4?style=for-the-badge&logo=qiskit&logoColor=white" alt="Qiskit" />
  <img src="https://img.shields.io/badge/Qiskit%20Aer-Simulator-0072C3?style=for-the-badge" alt="Qiskit Aer" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

A clean, well-documented **Qiskit** implementation and local simulation of a **2-input quantum AND logic gate**—also functioning as a **1-bit quantum multiplier**, since $A \times B = A \land B$ for binary inputs $\{0, 1\}$.

---

## ✨ Key Highlights

- **Quantum Superposition:** Uses Hadamard (`H`) gates on both input qubits to evaluate all four 2-bit combinations (`00`, `01`, `10`, `11`) in a single circuit design.
- **Reversible Logic:** Implements the classical `AND` operation using a **Toffoli (`CCX`) gate** on a 3-qubit register.
- **Local Simulation & Visualization:** Runs 1,024 shots on `AerSimulator`, prints clean line-by-line counts, and renders a distribution histogram via `plot_histogram`.

---

## 🧠 How It Works

```mermaid
flowchart LR
    A["q0, q1 = |0⟩"] --> B["Hadamard (H) Gates\nSuperposition: 00, 01, 10, 11"]
    B --> C["Measure q0 → c[2], q1 → c[1]"]
    C --> D["Toffoli (CCX) Gate\nq2 = q0 AND q1"]
    D --> E["Measure q2 → c[0]"]
    E --> F["AerSimulator (1024 shots)\n& Histogram"]
```

### Circuit Diagram

```text
     ┌───┐┌─┐    ░       ░    
q_0: ┤ H ├┤M├────░───■───░────
     ├───┤└╥┘┌─┐ ░   │   ░    
q_1: ┤ H ├─╫─┤M├─░───■───░────
     └───┘ ║ └╥┘ ░ ┌─┴─┐ ░ ┌─┐
q_2: ──────╫──╫──░─┤ X ├─░─┤M├
           ║  ║  ░ └───┘ ░ └╥┘
c: 3/══════╩══╩═════════════╩═
           2  1             0 
```

### Truth Table

Qiskit outputs measurement bitstrings in little-endian order (`c[2] c[1] c[0]` = `q0 q1 q2`):

| Bitstring (`q0 q1 q2`) | Input `A` (`q0`) | Input `B` (`q1`) | Output (`q2 = A ∧ B`) | Expected Distribution |
| :---: | :---: | :---: | :---: | :---: |
| `000` | `0` | `0` | **`0`** | ~25% |
| `010` | `0` | `1` | **`0`** | ~25% |
| `100` | `1` | `0` | **`0`** | ~25% |
| `111` | `1` | `1` | **`1`** | ~25% |

---

## 📁 Project Structure

```text
.
├── 2 Qubit AND.ipynb   # Main Jupyter notebook (circuit, simulation, histogram)
├── requirements.txt    # Python dependencies (qiskit, qiskit-aer, matplotlib, ipykernel)
├── .gitignore          # Excludes .venv/, __pycache__/, and Jupyter checkpoints
└── README.md           # Project documentation and setup guide
```

---

## 🛠️ Prerequisites

- **Python:** `3.10` – `3.12` *(recommended for `qiskit-aer` prebuilt wheel compatibility)*
- **Git:** For cloning the repository
- **IDE / Notebook Runner:** VS Code (with the Jupyter extension) or JupyterLab / Jupyter Notebook

---

## 🚀 Quick Start & Setup

### 1. Clone the Repository
```bash
git clone <YOUR_GITHUB_REPO_URL>
cd <your-repo-folder>
```

### 2. Create & Activate a Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

> [!NOTE]
> If your default `python` is `3.14+` and `qiskit-aer` fails to install, create the virtual environment with Python 3.12 instead: `py -3.12 -m venv .venv` (Windows) or `python3.12 -m venv .venv` (macOS/Linux).

### 3. Install Dependencies
```bash
pip install --upgrade -r requirements.txt
```

---

## ▶️ Running the Notebook

1. Open **`2 Qubit AND.ipynb`** in VS Code or Jupyter.
2. Select the **`.venv`** Python kernel in the top-right kernel picker.
3. Click **Run All** to execute Cells 1–5 in order.

> [!TIP]
> When re-testing, always run from **Cell 2** onward so `qc_multiplier` is freshly initialized and gates are not appended multiple times.

---

## 📊 Expected Output (Cell 5)

```text
000: 259
010: 264
100: 272
111: 229
```

Along with a rendered `plot_histogram` bar chart confirming an approximately equal (~25%) probability across all four valid `AND` truth-table states.
