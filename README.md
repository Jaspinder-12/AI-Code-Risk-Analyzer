# AICodeRisk 🔐

**An AI-powered Python code security analyzer that identifies potential vulnerabilities in AI-generated code and provides actionable remediation suggestions.**

AICodeRisk helps developers review AI-generated Python code for common security weaknesses before integrating it into their projects. It combines vulnerability detection with AI-assisted explanations to make security analysis more accessible and actionable.

## 🚀 Live Demo

[**Try AICodeRisk**](https://ai-code-risk-analyzer.ai.studio)

## ✨ Key Features

- **SQL Injection Detection:** Identifies potentially unsafe SQL queries and direct input concatenation.
- **Command Injection Detection:** Flags potentially dangerous command execution patterns.
- **Unsafe eval/exec Detection:** Detects risky use of Python's dynamic execution functions.
- **Path Traversal Detection:** Identifies code patterns that may allow unauthorized file access.
- **Hardcoded Secret Detection:** Flags potential API keys, credentials, and other sensitive values embedded in source code.
- **AI-Assisted Analysis:** Generates explanations and suggested fixes for detected vulnerabilities.
- **Structured JSON Reports:** Returns findings with severity, line numbers, descriptions, remediation suggestions, and confidence scores.

## 📋 Example JSON Output

```json
{
  "status": "success",
  "risk_level": "High",
  "vulnerabilities": [
    {
      "type": "SQL injection",
      "severity": "High",
      "line_number": 12,
      "description": "User input is directly concatenated into a SQL query.",
      "fix_suggestion": "Use parameterized queries or an ORM."
    }
  ],
  "confidence_score": 0.95
}
```

## 🎯 Why I Built This Project

AI coding assistants and large language models are increasingly used to generate application code. However, generated code can contain security weaknesses that developers may overlook.

AICodeRisk explores how AI-assisted security analysis can help identify common Python vulnerabilities, explain potential risks, and recommend safer coding practices.

The project also gives me practical experience with Python development, vulnerability detection, API integration, and secure coding concepts.

## 🏗️ Project Status

<code>Alpha | Early Development</code>

AICodeRisk is currently in its early development stage. Detection results should be treated as supplementary security guidance, not as a replacement for manual code review, static analysis, or professional security testing.

## 🤖 Supported AI Providers

AICodeRisk supports multiple AI providers for vulnerability explanations:

- **Google Gemini API:** Primary provider.
- **Hugging Face Inference API:** Fallback provider.

The fallback integration helps maintain analysis availability when the primary provider encounters rate limits or quota restrictions.

## ⚙️ Local Development

### Prerequisites

- Python 3.9 or later
- Google Gemini API key
- Hugging Face API token

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Jaspinder-12/AI-Code-Risk-Analyzer.git
cd AI-Code-Risk-Analyzer
```

**2. Create a `.env` file** in the project root directory.

**3. Add your API credentials**

```env
GOOGLE_API_KEY=your_gemini_api_key_here
HF_API_TOKEN=your_huggingface_token_here
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Start the backend**

```bash
python backend/app.py
```

## 🛣️ Future Roadmap

- [ ] GitHub integration for automated pull request scanning.
- [ ] Visual Studio Code extension.
- [ ] CI/CD pipeline security scanning integration.
- [ ] Expanded vulnerability detection coverage.
- [ ] Improved reporting and remediation guidance.

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork this repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/amazing-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "Add some amazing feature"
   ```

4. Push your branch:

   ```bash
   git push origin feature/amazing-feature
   ```

5. Open a Pull Request.

## 🔒 Security Note

**Never commit API keys, tokens, or other sensitive credentials.**

- Keep credentials in your local `.env` file.
- Ensure `.env` is included in `.gitignore`.
- Never publish API tokens in source code or public repositories.

## 👨‍💻 Author

**Jaspinder Singh**

- GitHub: [@Jaspinder-12](https://github.com/Jaspinder-12)
- LinkedIn: [linkedin.com/in/jaspinder29](https://linkedin.com/in/jaspinder29)
- Email: [jaspinder168singh@gmail.com](mailto:jaspinder168singh@gmail.com)

---

*Built to explore the intersection of AI, Python development, and application security.*
