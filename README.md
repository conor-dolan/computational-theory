# Computational Theory

## Project overview

This project implements the SHA-256 cryptographic hash function in Python as part of the Computational Theory assessment.

The main work is contained in [`problems.ipynb`](problems.ipynb), which develops the implementation incrementally across six problems. It covers data representation, bitwise operations, round constant generation, message padding and parsing, the compression function, and the complete SHA-256 algorithm.

The notebook combines theoretical explanations, Python implementations and tests against Python's built-in `hashlib.sha256()` for verification.

## Requirements

- Python 3.13 or later
- pip

## Installation and setup

You need Python 3 and `pip`. The repository lists its Python dependencies in
[`requirements.txt`](requirements.txt).

From the repository directory, create and activate a virtual environment:

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the listed dependencies:

```text
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

[`requirements.txt`](requirements.txt) is the source of truth for the
project's dependencies. Install from that file rather than maintaining a
separate package list in this README.

## Running the project

Launch the notebook from the repository directory with either Jupyter Notebook:

```console
jupyter notebook problems.ipynb
```

or JupyterLab:

```console
jupyter lab problems.ipynb
```

These commands should be run after activating `.venv`, so Jupyter uses the
environment where the project dependencies were installed. In the browser,
select the Python kernel associated with `.venv` (usually shown as
`Python 3` or `Python (computational-theory)`) before running the cells.

## Repository structure

| File | Purpose |
| --- | --- |
| [`problems.ipynb`](problems.ipynb) | Main Jupyter notebook containing the project problems, explanations, and executable Python examples. |
| [`requirements.txt`](requirements.txt) | Python dependency list used to set up the project environment. |
| [`AGENTS.md`](AGENTS.md) | Repository guidance for contributors and documentation style. |
| [`.gitignore`](.gitignore) | Lists generated files and local environment files that Git should ignore. |
