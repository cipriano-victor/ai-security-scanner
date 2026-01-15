# AI Security Scanner - Nextwork AI with Security Series

This project is an AI-powered security scanner that analyzes code snippets for potential vulnerabilities using Google's Gemini API. It highlights common security issues such as SQL injection, weak cryptography, and hardcoded credentials.

Credits to NextWork for the learning material and images used in this project.
- [Build an AI Security Scanner with Gemini](https://learn.nextwork.org/projects/ai-security-audit)

![Scanner Architecture](docs/scanner-architecture.png)

## Features
- Real-world scanning for security vulnerabilities.
- Highlights vulnerabilities in the output using colored text for better visibility.
- Utilizes Google's Gemini API for advanced code analysis.
- Easy to extend with additional vulnerability checks.

## Ideas to Extend It Further
- Scan entire directories - Loop through all .py files in a folder
- Generate reports - Save results to a JSON or HTML file
- CI/CD integration - Run the scanner automatically on every commit
- Custom rules - Add custom security patterns to check for
- Auto-fix mode - Generate and apply secure code alternatives

## Installation
1. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  
```

2. Install the required packages:
   
```bash
pip install -r requirements.txt
```

3. Set up your environment variables:
    - Create a `.env` file in the project root directory.
    - Add your Google Gemini API key:

```bash
GOOGLE_API_KEY=your_google_api_key_here
```

## Usage
```bash
python scanner.py vulnerable.py 
```
With `vulnerable.py` containing code snippets to be analyzed.