# 2-Qubit Quantum AND Gate (2-Input Quantum Multiplier)

A Qiskit implementation and simulation of a **2-input quantum AND logic gate** (also functioning as a **1-bit quantum multiplier**, since $A \times B = A \land B$ for binary inputs $0$ and $1$).

---

## Overview

This project builds a 3-qubit quantum circuit that:
1. Places two input qubits (`q0`, `q1`) into an equal superposition using **Hadamard (`H`) gates** so all four 2-bit input states (`00`, `01`, `10`, `11`) are tested simultaneously.
2. Computes `q0 AND q1` onto a target qubit (`q2`) using a **Toffoli (`CCX`) gate**.
3. Simulates the circuit on Qiskit's `AerSimulator` (1,024 shots), prints the measurement counts line-by-line, and plots a histogram of the truth table.

---

## Circuit & Truth Table

- **Qubits:** `q0` (Input A), `q1` (Input B), `q2` (Output = $A \land B$)
- **Classical Bits:** `c[2]` $\leftarrow$ `q0`, `c[1]` $\leftarrow$ `q1`, `c[0]` $\leftarrow$ `q2`

Qiskit prints measurement bitstrings in little-endian order (`c[2] c[1] c[0]` = `q0 q1 q2`):

| Bitstring (`q0 q1 q2`) | Input `A` (`q0`) | Input `B` (`q1`) | Output (`q2`) | Expected Probability |
| :---: | :---: | :---: | :---: | :---: |
| `000` | `0` | `0` | **`0`** | ~25% |
| `010` | `0` | `1` | **`0`** | ~25% |
| `100` | `1` | `0` | **`0`** | ~25% |
| `111` | `1` | `1` | **`1`** | ~25% |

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

---

## Project Structure

```text
.
├── 2 Qubit AND.ipynb   # Main Jupyter notebook with circuit, simulation, and visualization
├── requirements.txt    # Python dependencies (qiskit, qiskit-aer, matplotlib, ipykernel)
├── .gitignore          # Excludes .venv/, __pycache__/, and Jupyter checkpoints
└── README.md           # Project documentation and setup guide
```

---

## Prerequisites

- **Python 3.10 – 3.12** *(recommended for `qiskit-aer` wheel compatibility)*
- **Git**
- **VS Code** (with the Jupyter extension) or **JupyterLab / Jupyter Notebook**

---

## Setup Guide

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
*(If your default `python` is 3.14+ and `qiskit-aer` fails to install, use `py -3.12 -m venv .venv`.)*

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install --upgrade -r requirements.txt
```

---

## How to Run

1. Open `2 Qubit AND.ipynb` in VS Code or Jupyter.
2. Select the **`.venv`** Python kernel in the top-right kernel selector.
3. Click **Run All** to execute Cells 1 through 5 in order.

> **Tip:** Always run from Cell 2 onward when re-testing so gates are not appended multiple times to `qc_multiplier`.

---

## Example Output (Cell 5)

```text
000: 259
010: 264
100: 272
111: 229
```
Followed by a bar chart (`plot_histogram`) showing the ~25% distribution across all four valid AND truth-table states.
