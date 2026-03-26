# 🔍 AI Code Reviewer

A minimal and clean Apple-style interface for automated Python code analysis and formatting. This tool uses `flake8` for style checking, `radon` for complexity analysis, and `black` for automated code formatting.

## ✨ Features

- **Automated Style Review**: Identifies PEP8 issues using `flake8`.
- **Complexity Analysis**: Calculates Cyclomatic Complexity and Maintainability Index using `radon`.
- **Code Formatting**: Automatically formats Python code using `black`.
- **Interactive UI**: Built with Streamlit for a smooth, responsive experience.
- **Reporting**: Generates and exports comprehensive JSON reports of the analysis results.
- **File Management**: Upload your own `.py` files or use the provided example for testing.

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- `pip` (Python package installer)

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd ai-code-reviewer
   ```

2. **Set up a virtual environment (recommended)**:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On macOS/Linux
   .venv\Scripts\activate     # On Windows
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## 💻 Usage

To run the application locally, use the following command:

```bash
streamlit run app.py
```

Once the server is running, the application will be accessible at `http://localhost:8501`.

### How to use the tool:
1. **Upload a File**: Use the sidebar to upload a `.py` file or check "Use example file".
2. **Edit Code**: You can optionally edit the source code directly in the web editor.
3. **Run Analysis**: Click the "Run Analysis" button to start the review process.
4. **View Results**:
   - **Summary**: Quick overview of issues and metrics.
   - **Flake8 Issues**: Detailed list of style violations.
   - **Complexity**: Tabulated cyclomatic complexity per function.
   - **Formatted Code**: Preview and download the code formatted by `black`.
5. **Export**: Download a full JSON report from the "Export / Reports" tab.

## 📂 Project Structure

- `app.py`: Main Streamlit application and UI logic.
- `core/`:
  - `code_analysis.py`: Logic for running `flake8` and `radon`.
  - `formatter.py`: Logic for running `black` on the source code.
  - `utils.py`: File I/O and helper functions.
- `inputs/`: Temporary storage for uploaded files.
- `outputs/`: Storage for formatted code versions.
- `reports/`: Storage for generated analysis reports.

## 🛠️ Built With

- [Streamlit](https://streamlit.io/) - The fastest way to build and share data apps.
- [Flake8](https://flake8.pycqa.org/) - Tool for style guide enforcement.
- [Radon](https://radon.readthedocs.io/) - Tool for computing code metrics.
- [Black](https://black.readthedocs.io/) - The uncompromising Python code formatter.
- [Pandas](https://pandas.pydata.org/) & [Matplotlib](https://matplotlib.org/) - For data handling and visualization.


DEPLOYMENT :-
https://jgmqxoaptndlsravfmjpxg.streamlit.app/
