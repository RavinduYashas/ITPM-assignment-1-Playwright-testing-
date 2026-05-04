# Playwright Test Automation for Chat Singlish Transliteration

This repository contains the automated test suite for evaluating the accuracy of the **Chat Sinhala** transliteration function on the [Pixelssuite Chat Translator](https://www.pixelssuite.com/chat-translator).

## Student Details
- **Registration Number:** IT23185470
- **Assignment:** IT3040 - ITPM Assignment 1 (Option 1)
- **GitHub Repository:** [https://github.com/RavinduYashas/ITPM-assignment-1-Playwright-testing-](https://github.com/RavinduYashas/ITPM-assignment-1-Playwright-testing-)

## Project Structure
- `IT23185470_test_automation.py`: The main Playwright automation script.
- `IT23185470_Test cases.xlsx`: Excel file containing 50 test cases and the results.
- `IT23185470_requirements.txt`: List of Python dependencies.
- `README.md`: This file with instructions.

## Prerequisites
- Python 3.8 or higher installed on your system.
- Node.js (required by Playwright).

## Installation

1. **Clone the repository** (or extract the zip folder):
   ```bash
   cd IT23185470
   ```

2. **Install Python dependencies:**
   It is recommended to use a virtual environment.
   ```bash
   pip install -r IT23185470_requirements.txt
   ```

3. **Install Playwright Browsers:**
   ```bash
   playwright install chromium
   ```

## Running the Tests

To run the automated tests, simply execute the script:

```bash
python IT23185470_test_automation.py
```

### Optional Custom Execution
If you wish to specify custom parameters (e.g., watching the execution in slow motion):

```bash
python IT23185470_test_automation.py --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --slow-mo-ms 200 --save-every 1 --keep-open
```

### Advanced Options
The script supports several command-line arguments for customization:

- `--excel`: Path to the input Excel file (default: `IT23185470_Test cases.xlsx`)
- `--headless`: Run the browser in headless mode (no UI visible).
- `--url`: Target URL (default: `https://www.pixelssuite.com/chat-translator`)
- `--wait-ms`: Time to wait for the translation to appear (default: 5000ms).

Example with headless mode:
```bash
python IT23185470_test_automation.py --headless
```

## Results
After the script finishes, the execution results (Actual Output and Status) are saved back into the `IT23185470_Test cases.xlsx` file in the **" Test cases"** sheet.
