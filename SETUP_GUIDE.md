# LocalAI VS Code Extension - Setup Guide

## 📦 Installation

### From VS Code Marketplace (Recommended)
1. Open **Visual Studio Code**
2. Press `Ctrl+Shift+X` (Windows/Linux) or `Cmd+Shift+X` (Mac)
3. Search for **"LocalAI"**
4. Click the **Install** button
5. Reload VS Code when prompted

### From VSIX File (Manual)
If you have a .vsix file:
```bash
code --install-extension localai-[version].vsix
```

### From Source (Development)
```bash
# Clone the repository
git clone https://github.com/localai/localai.git
cd localai

# Install dependencies
npm install

# Build the extension
npm run build

# Install in VS Code
code --install-extension extensions/vscode/out/localai-*.vsix
```

## ⚙️ Initial Configuration

### 1. Create Configuration File
Create a `.continue` folder in your home directory with a `config.json`:

**Windows:**
```
C:\Users\[YourUsername]\.continue\config.json
```

**Mac/Linux:**
```
~/.continue/config.json
```

### 2. Basic Configuration Example
```json
{
  "models": [
    {
      "title": "GPT-4",
      "provider": "openai",
      "model": "gpt-4",
      "apiKey": "your-api-key-here"
    }
  ],
  "temperature": 0.7,
  "maxTokens": 4096,
  "autoScroll": true
}
```

### 3. Supported AI Providers

#### OpenAI
```json
{
  "title": "GPT-4",
  "provider": "openai",
  "model": "gpt-4",
  "apiKey": "sk-..."
}
```

#### Anthropic (Claude)
```json
{
  "title": "Claude 3 Opus",
  "provider": "anthropic",
  "model": "claude-3-opus-20240229",
  "apiKey": "sk-ant-..."
}
```

#### Local Models (Ollama)
```json
{
  "title": "Mistral Local",
  "provider": "ollama",
  "model": "mistral",
  "apiBase": "http://localhost:11434"
}
```

#### Azure OpenAI
```json
{
  "title": "Azure GPT-4",
  "provider": "azure",
  "model": "gpt-4",
  "apiKey": "your-azure-api-key",
  "apiBase": "https://your-resource.openai.azure.com"
}
```

## 🎯 Getting Started

### First Steps
1. **Open Chat**: Press `Ctrl+Alt+L` (Windows/Linux) or `Cmd+Option+L` (Mac)
2. **Type a question**: Ask anything about your code
3. **Apply suggestions**: Click "Apply" to accept suggestions

### Key Shortcuts
| Action | Windows/Linux | Mac |
|--------|---------------|-----|
| Open Chat | `Ctrl+Alt+L` | `Cmd+Option+L` |
| Edit Code | `Ctrl+Alt+E` | `Cmd+Option+E` |
| Run Agent | `Ctrl+Shift+A` | `Cmd+Shift+A` |
| Accept Suggestion | `Tab` | `Tab` |
| Reject | `Esc` | `Esc` |

## 📚 Common Tasks

### Ask Questions About Code
```
1. Select code or open file
2. Press Ctrl+Alt+L (open chat)
3. Type: "What does this function do?"
4. Read the explanation
```

### Edit Code with AI
```
1. Select the code to modify
2. Press Ctrl+Alt+E (edit with AI)
3. Describe what you want: "Add error handling"
4. Review changes and click Apply
```

### Use Tab Autocomplete
```
1. Start typing code
2. LocalAI will suggest completions
3. Press Tab to accept
4. Press Escape to dismiss
```

### Run Multi-Step Agent
```
1. Press Ctrl+Shift+A (run agent)
2. Describe the task: "Refactor this class and add unit tests"
3. Review each step
4. Approve to apply changes
```

## 🔧 Advanced Configuration

### Multiple Models
```json
{
  "models": [
    {
      "title": "GPT-4 (Expensive)",
      "provider": "openai",
      "model": "gpt-4",
      "apiKey": "sk-..."
    },
    {
      "title": "Local Mistral (Free)",
      "provider": "ollama",
      "model": "mistral",
      "apiBase": "http://localhost:11434"
    }
  ]
}
```

### Language-Specific Settings
```json
{
  "models": [...],
  "systemPrompts": {
    "python": "You are an expert Python developer. Follow PEP 8 guidelines.",
    "javascript": "You are an expert JavaScript developer. Use modern ES6+ syntax.",
    "rust": "You are an expert Rust developer. Focus on memory safety and performance."
  },
  "contextLength": 8000,
  "temperature": 0.7
}
```

### Exclude Patterns
```json
{
  "models": [...],
  "excludePatterns": [
    "node_modules",
    ".git",
    "dist",
    "build",
    "*.pyc",
    "__pycache__"
  ]
}
```

## 🐛 Troubleshooting

### Extension Not Showing

**Windows/Linux:**
```bash
# Reload VS Code
Ctrl+R

# Or restart the extension
Ctrl+K Ctrl+R
```

**Mac:**
```bash
# Reload VS Code
Cmd+R
```

### Chat Not Working

1. **Check configuration file exists:**
   - Windows: `C:\Users\[YourUsername]\.continue\config.json`
   - Mac/Linux: `~/.continue/config.json`

2. **Verify API credentials:**
   - Test your API key with provider
   - Check API usage limits
   - Verify correct model name

3. **Check internet connection:**
   ```bash
   ping openai.com
   ```

4. **View debug console:**
   - Press `Ctrl+Shift+I` (Developer Tools)
   - Check Console tab for errors

### Slow Responses

1. **Check API provider status:**
   - OpenAI: https://status.openai.com
   - Anthropic: https://status.anthropic.com

2. **Reduce token limits:**
   ```json
   {
     "maxTokens": 2048,
     "temperature": 0.5
   }
   ```

3. **Switch to faster model:**
   ```json
   {
     "model": "gpt-3.5-turbo"  // Instead of gpt-4
   }
   ```

4. **Check system resources:**
   - Free up RAM
   - Close other applications
   - Check CPU usage

### Commands Not Recognized

1. **Reload extension:**
   ```
   Ctrl+Shift+P > Developer: Reload Window
   ```

2. **Check VS Code version:**
   - Must be 1.70.0 or higher
   - Update: Help → Check for Updates

3. **Verify extension is active:**
   ```bash
   code --list-extensions | grep -i localai
   ```

## 🔐 Security

- LocalAI does not store your code
- API keys are stored locally in `.continue/config.json`
- All communication is encrypted over HTTPS
- Telemetry is anonymous and can be disabled in settings

### Disable Telemetry
```json
{
  "models": [...],
  "disableTelemetry": true
}
```

## 📞 Getting Help

- **Documentation**: [docs.localai.dev](https://docs.localai.dev)
- **GitHub Issues**: [github.com/localai/localai/issues](https://github.com/localai/localai/issues)
- **Email Support**: support@localai.dev
- **Security Issues**: security@localai.dev

## 🚀 Tips & Tricks

### Set Model by File Type
```json
{
  "models": [...],
  "perFile": {
    "*.py": {
      "model": "gpt-4"
    },
    "*.js": {
      "model": "gpt-3.5-turbo"
    }
  }
}
```

### Custom Keyboard Shortcuts
Add to VS Code keybindings.json:
```json
[
  {
    "key": "ctrl+l",
    "command": "localai.focusContinueInput"
  },
  {
    "key": "ctrl+i",
    "command": "localai.focusEdit"
  }
]
```

### Use as Your Daily AI Assistant
1. Keep chat panel open
2. Ask questions as you code
3. Use for documentation
4. Get refactoring suggestions
5. Learn new patterns

## 📈 Performance Tips

1. **Use appropriate model:**
   - GPT-4 for complex tasks
   - GPT-3.5-turbo for quick questions
   - Local models for privacy

2. **Optimize context:**
   - Limit `maxTokens`
   - Exclude large folders
   - Use `.continueignore`

3. **Monitor usage:**
   - Track API costs
   - Set spending limits
   - Use analytics

## 🎓 Learning Resources

- [LocalAI Documentation](https://docs.localai.dev)
- [VS Code Extension Guide](https://code.visualstudio.com/api)
- [Prompt Engineering Tips](https://docs.localai.dev/guides/prompts)
- [API Reference](https://docs.localai.dev/api)

---

**Welcome to LocalAI! Start coding smarter with AI assistance.** 🚀
