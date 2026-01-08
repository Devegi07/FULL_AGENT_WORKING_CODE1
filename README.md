# 🤖 AI GitHub Workflow Fixer

**An intelligent AI agent that automatically monitors, diagnoses, and fixes your GitHub Actions workflow failures.**

Powered by Azure OpenAI (Claude Sonnet 4.5) | Built with Python

---

## 🎯 What It Does

This agent runs on your machine and:

1. **👀 Watches** your GitHub workflows for failures
2. **🧠 Analyzes** errors using AI (Azure OpenAI)
3. **🔧 Fixes** code errors automatically (typos, syntax, config)
4. **💡 Diagnoses** runtime errors (missing files, services down)
5. **📋 Creates** pull requests with fixes
6. **✅ Validates** fixes by re-running workflows

**No more manually fixing CI/CD errors!**

---

## 🌟 Key Features

✅ **Fully Automatic** - Fixes workflow errors without human help  
✅ **Smart Classification** - Knows what it can fix vs. what needs human attention  
✅ **Iterative** - Keeps trying until workflow passes (up to 3 attempts)  
✅ **Safe** - All fixes go through PRs for review  
✅ **Clean Output** - Professional terminal interface  

---

## 📦 What You Need

### **Required:**
- Python 3.8 or higher
- GitHub account with a repository
- GitHub Personal Access Token ([Create one here](https://github.com/settings/tokens))
- Azure OpenAI API key ([Get it here](https://azure.microsoft.com/en-us/products/ai-services/openai-service))
- Self-hosted GitHub Actions runner (for local file operations)

### **Permissions Needed:**
- **GitHub Token:** `repo`, `workflow` scopes
- **Azure OpenAI:** Access to GPT-4 or Claude models

---

## 🚀 Quick Setup

### **Step 1: Clone & Install**

```bash
# Clone the repository
git clone https://github.com/yourusername/ai-workflow-fixer.git
cd ai-workflow-fixer

# Install dependencies
pip install -r requirements.txt
```

### **Step 2: Configure**

Create `agents/config.py` with your credentials:

```python
# GitHub Settings
GITHUB_TOKEN = "ghp_your_token_here"
REPO_NAME = "yourusername/your-repo-name"

# Azure OpenAI Settings
AZURE_OPENAI_ENDPOINT = "https://your-resource.openai.azure.com/"
AZURE_OPENAI_API_KEY = "your_azure_key_here"
DEPLOYMENT_NAME = "your-deployment-name"  # e.g., "gpt-4" or "claude-sonnet"
API_VERSION = "2024-02-15-preview"
```

### **Step 3: Run**

```bash
python -m agents.agent
```

That's it! The agent will monitor your workflows and fix errors automatically.

---

## 📖 How It Works

### **For Code Errors (Auto-Fixed):**

```
🔍 Detects workflow failure
   ↓
🧠 AI analyzes the error
   ↓
✏️ Generates a fix
   ↓
🌿 Creates a new branch
   ↓
📋 Opens a pull request
   ↓
✅ Re-runs workflow to verify
```

**Example:**
- **Error Found:** `echho: command not found`
- **AI Fix:** Changed `echho` to `echo`
- **Result:** Workflow passes ✅

### **For Runtime Errors (Diagnostic Help):**

```
🔍 Detects workflow failure
   ↓
🧠 AI diagnoses the problem
   ↓
💡 Shows you what to check
   ↓
👤 You fix the issue
   ↓
🔄 Agent re-runs workflow
```

**Example:**
- **Error Found:** `File not found: data.csv`
- **AI Suggests:** Create the file or check the path
- **You Do:** Upload `data.csv` to the runner
- **Result:** Workflow passes ✅

---

## 📁 Project Structure & File Descriptions

```
ai-workflow-fixer/
│
├── agents/
│   ├── agent.py              # 🎯 Main orchestrator - runs the whole process
│   ├── github_monitor.py     # 📡 GitHub API communication - fetches workflow logs
│   ├── workflow_fixer.py     # 🔧 Git operations - creates branches, commits, PRs
│   ├── llm_analyzer.py       # 🧠 AI brain - analyzes errors and generates fixes
│   └── config.py             # ⚙️ Configuration - your tokens & settings (YOU CREATE THIS)
│
├── .github/workflows/         # 📋 Your workflows (monitored by the agent)
├── README.md                  # 📖 This file
├── requirements.txt           # 📦 Python packages needed
└── .gitignore                 # 🔒 Keeps secrets safe
```

### **What Each File Does:**

| File | Purpose | Key Functions |
|------|---------|---------------|
| **`agent.py`** | Main control center | Monitors workflows, decides what to do, coordinates all other files |
| **`github_monitor.py`** | Talks to GitHub | `get_failed_workflows()` - finds failures<br>`get_workflow_logs()` - fetches error details<br>`rerun_workflow()` - re-runs after fixing |
| **`workflow_fixer.py`** | Makes changes on GitHub | `get_workflow_file()` - finds the broken file<br>`create_branch_and_fix_with_custom_name()` - creates PR<br>`trigger_workflow_on_branch()` - starts workflow |
| **`llm_analyzer.py`** | AI intelligence | `classify_error_intelligently()` - static vs runtime<br>`analyze_and_fix_workflow()` - generates fixes<br>`generate_server_diagnostics()` - runtime help |
| **`config.py`** | Your settings | Stores GitHub token, Azure OpenAI credentials (YOU MUST CREATE THIS) |

---

## 📋 Requirements

Create `requirements.txt`:

```txt
PyGithub==2.1.1      # GitHub API library
openai==1.12.0       # Azure OpenAI client
PyYAML==6.0.1        # Parse YAML workflows
requests==2.31.0     # HTTP requests
```

Install with:
```bash
pip install -r requirements.txt
```

---

## 💡 Example Output

### **✅ Successful Auto-Fix:**

```
🔍 Monitoring workflows...

======================================================================
❌ WORKFLOW FAILURE DETECTED
======================================================================
Workflow: CI Build
Branch:   main
Run ID:   123456789
======================================================================

❌ Step: Run Tests
   Error: The term 'echho' is not recognized as a cmdlet

======================================================================
🔧 FIXING STATIC ERROR
======================================================================

✅ Fix: Fixed 'echho' to 'echo'

⏳ Creating fix branch and applying changes...
✅ Fix applied to branch: ai-fix-main
📋 PR: https://github.com/yourrepo/pull/42

⏳ Triggering workflow...
⏳ Waiting for workflow on 'ai-fix-main'... (30s) ✅

======================================================================
✅ WORKFLOW PASSED
======================================================================
   All issues resolved in 1 iteration(s)
======================================================================
```

### **💡 Runtime Error (Needs Your Help):**

```
❌ Step: Delete File
   Error: Cannot find path 'C:\data\sample.xlsx'

======================================================================
🔍 RUNTIME/SERVER ERROR - DIAGNOSTIC MODE
======================================================================

📌 ERROR TYPE: File Not Found
🔍 ROOT CAUSE: File does not exist on the runner

📌 POSSIBLE CAUSES:
   1. File was deleted or moved
   2. Wrong file path in workflow
   3. File exists on different machine

✅ SUGGESTED ACTIONS:
   1. Check if file exists: dir C:\data\
   2. Create the file if missing
   3. Verify runner has access

💡 LOCAL SERVER:
   Create C:\data\sample.xlsx on your self-hosted runner

======================================================================

⚠️  MANUAL ACTION REQUIRED

Have you resolved this issue? (y/n):
```

---

## 🛠️ What Can It Fix?

| Error Type | Agent Action | Example |
|------------|--------------|---------|
| **Command typo** | ✅ Auto-fixes | `echho` → `echo` |
| **YAML syntax error** | ✅ Auto-fixes | Missing quotes, wrong indentation |
| **Wrong API endpoint** | ✅ Auto-fixes | `/api/v1/user` → `/api/v2/users` |
| **Missing environment variable** | ✅ Auto-fixes | Adds variable to workflow |
| **File not found** | 💡 Diagnostic help | Tells you to create the file |
| **Service down** | 💡 Diagnostic help | Suggests restarting service |
| **Permission denied** | 💡 Diagnostic help | Helps troubleshoot permissions |

---

## ⚙️ Configuration

### **Change Max Retry Attempts**

Edit `agent.py` (line 19):
```python
MAX_ITERATIONS = 3  # Try fixing up to 3 times
```

### **Change Workflow Timeout**

Edit `agent.py` (line 634):
```python
timeout=300  # Wait 5 minutes for workflow (default: 300 seconds)
```

---

## 🔒 Security Best Practices

1. **Never commit `config.py`** with your tokens
2. **Add to `.gitignore`:**
   ```
   agents/config.py
   __pycache__/
   *.pyc
   .env
   ```

3. **Use environment variables** for production:
   ```python
   import os
   GITHUB_TOKEN = os.getenv("GITHUB_TOKEN")
   AZURE_OPENAI_API_KEY = os.getenv("AZURE_OPENAI_KEY")
   ```

4. **Limit GitHub token permissions:**
   - ✅ `repo` (read/write repository)
   - ✅ `workflow` (manage workflows)
   - ❌ Don't give admin access

---

## ❓ FAQ

**Q: Will it work with GitHub-hosted runners?**  
**A:** Partially. It fixes code errors automatically, but runtime errors (like file operations, local services) need self-hosted runners.

**Q: What if the AI makes a wrong fix?**  
**A:** All fixes go through pull requests. Review the changes before merging. If the workflow still fails, the agent will try again (up to 3 times).

**Q: Can I use a different AI model?**  
**A:** Yes! Edit `llm_analyzer.py` to use OpenAI, Anthropic Claude, or any other LLM API.

**Q: Does it support multiple workflows?**  
**A:** Yes! It automatically detects and processes all failed workflows in your repository.

**Q: How much does it cost?**  
**A:** Only Azure OpenAI API usage. Each analysis costs ~$0.01-0.05 depending on your model.

**Q: Can I run it as a background service?**  
**A:** Yes! Use a scheduler (cron, Task Scheduler) or run it in a loop:
```python
while True:
    main()
    time.sleep(300)  # Check every 5 minutes
```

---

## 🤝 Contributing

Found a bug? Have an idea? Contributions welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -m "Add feature"`
4. Push to branch: `git push origin feature-name`
5. Open a pull request

---

## 📝 License

MIT License - See [LICENSE](LICENSE) file for details

---

## 🙏 Acknowledgments

- Built with [PyGithub](https://github.com/PyGithub/PyGithub)
- Powered by [Azure OpenAI](https://azure.microsoft.com/products/ai-services/openai-service)
- Inspired by autonomous AI agents

---

## 📞 Support

- **Issues:** [Report a bug](https://github.com/yourusername/ai-workflow-fixer/issues)
- **Discussions:** [Ask questions](https://github.com/yourusername/ai-workflow-fixer/discussions)
- **Email:** your-email@example.com

---

<p align="center">
  <strong>🚀 Stop fixing CI/CD errors manually!</strong><br>
  ⭐ Star this repo if it saves you time!
</p>

---

## 🎬 Quick Start Checklist

- [ ] Install Python 3.8+
- [ ] Clone this repository
- [ ] Run `pip install -r requirements.txt`
- [ ] Create `agents/config.py` with your tokens
- [ ] Set up self-hosted runner (optional but recommended)
- [ ] Run `python -m agents.agent`
- [ ] Watch the magic happen! ✨

**Need help?** [Open an issue](https://github.com/yourusername/ai-workflow-fixer/issues/new) and we'll assist you!
