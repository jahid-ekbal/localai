# LocalAI - VS Code Extension

<div align="center">

![LocalAI logo](media/readme.png)

<h1>LocalAI - Intelligent Coding Assistant for VS Code</h1>

<a target="_blank" href="https://opensource.org/licenses/Apache-2.0" style="background:none">
    <img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" style="height: 22px;" />
</a>
<a target="_blank" href="https://github.com/localai/localai" style="background:none">
    <img src="https://img.shields.io/badge/GitHub-LocalAI-%23000.svg?logo=github" style="height: 22px;" />
</a>
<a target="_blank" href="https://docs.localai.dev" style="background:none">
    <img src="https://img.shields.io/badge/Docs-LocalAI-%2300C7FD.svg" style="height: 22px;" />
</a>

<p></p>

</div>

## ✨ What is LocalAI?

LocalAI is a powerful AI assistant extension for VS Code that helps you code faster and smarter. It provides intelligent code completion, chat-based assistance, automated refactoring, and much more—all integrated directly into your editor.

## 🚀 Features

### 🤖 **AI Agent**
- Intelligent multi-step code tasks
- Automated refactoring and optimization
- Context-aware code generation
- Works on complex coding challenges

### 💬 **Chat & Q&A**
- Ask coding questions in natural language
- Get instant explanations of code
- Request specific modifications
- Maintain conversation context

### ✏️ **Code Editing**
- Select and modify code with AI
- Preview changes before applying
- One-click application of suggestions
- Support for multiple file edits

### 🚀 **Intelligent Autocomplete**
- Context-aware inline suggestions
- Function and API completions
- Multi-line code generation
- Works across all supported languages

### ⚙️ **Highly Customizable**
- Support for multiple AI models
- Custom system prompts per language
- Local model support (Ollama, LM Studio)
- Privacy-focused configuration options

## 📦 Installation

### Quick Install (VS Code Marketplace)
1. Open VS Code
2. Press `Ctrl+Shift+X` / `Cmd+Shift+X`
3. Search for **LocalAI**
4. Click **Install**
5. Reload VS Code

### Manual Installation
```bash
# Clone the repository
git clone https://github.com/localai/localai
cd localai/extensions/vscode

# Install dependencies
npm install

# Build the extension
npm run build

# Install in VS Code
code --install-extension out/localai-*.vsix
```

## 🎯 Quick Start Guide

### Opening the Chat Panel
- **Windows/Linux**: `Ctrl+Alt+L`
- **Mac**: `Cmd+Option+L`
- Or click the LocalAI icon in the activity bar

### Editing Code with AI
1. Select code you want to modify
2. Press `Ctrl+Alt+E` (Windows/Linux) or `Cmd+Option+E` (Mac)
3. Describe the changes you want
4. Review and apply the suggestions

### Inline Autocomplete
- Start typing and LocalAI suggests completions
- Press `Tab` to accept, `Esc` to dismiss
- Customize in Settings → LocalAI

### Using the Agent
1. Open Command Palette: `Ctrl+K` / `Cmd+K`
2. Search for "LocalAI: Run Agent"
3. Describe your multi-step task
4. Let AI handle the implementation

## ⌨️ Keyboard Shortcuts

| Command | Windows/Linux | Mac |
|---------|---------------|-----|
| Open Chat | `Ctrl+Alt+L` | `Cmd+Option+L` |
| Edit with AI | `Ctrl+Alt+E` | `Cmd+Option+E` |
| Command Palette | `Ctrl+K` | `Cmd+K` |
| Accept Suggestion | `Tab` | `Tab` |
| Reject Suggestion | `Esc` | `Esc` |

## ⚙️ Configuration

### Basic Setup

Create `.continue/config.json` in your home directory:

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
  "autoScroll": true
}
```

### VS Code Settings

Go to **Settings** → **Extensions** → **LocalAI**:

- `localai.enableAutocomplete` - Enable inline suggestions
- `localai.enableChat` - Enable chat panel
- `localai.temperature` - Model temperature (0-2)
- `localai.maxTokens` - Maximum tokens per response
- `localai.autoScroll` - Auto-scroll chat to latest message

### Supported Models

**Cloud Providers:**
- OpenAI (GPT-4, GPT-3.5-Turbo, etc.)
- Anthropic (Claude, Claude 3)
- Cohere
- HuggingFace

**Local Models:**
- Ollama (Mistral, Llama 2, etc.)
- LM Studio
- Text Generation WebUI
- vLLM

**Enterprise:**
- Azure OpenAI
- Self-hosted deployments

## 🔧 Troubleshooting

### Extension Not Appearing

```bash
# Verify installation
code --list-extensions | grep -i localai

# Check VS Code version
code --version
# Should be 1.70.0 or higher

# Reload VS Code
Ctrl+R or Cmd+R
```

### Chat Not Working

1. Check your API credentials in `.continue/config.json`
2. Verify internet connection
3. Check that the model provider is accessible
4. Open Developer Console: `Ctrl+Shift+I`
5. Look for error messages

### Autocomplete Disabled

- Check Settings → LocalAI → Enable Autocomplete
- Verify your model configuration
- Ensure API keys have proper permissions

### Slow Responses

- Check internet connection
- Verify model availability with provider
- Monitor system resources (RAM, CPU)
- Try increasing timeout in settings
- Use a faster model if available

### Configuration File Not Found

1. Create `.continue` directory in home:
   - Windows: `C:\Users\[Username]\.continue`
   - Mac: `~/.continue`
   - Linux: `~/.continue`

2. Create `config.json` with model settings

3. Restart VS Code

## 📚 Full Documentation

- **[Getting Started](https://docs.localai.dev/getting-started)** - Detailed setup guide
- **[Configuration Guide](https://docs.localai.dev/configuration)** - Advanced options
- **[Model Setup](https://docs.localai.dev/models)** - Configure AI models
- **[Features](https://docs.localai.dev/features)** - Detailed feature documentation
- **[API Reference](https://docs.localai.dev/api)** - Developer reference
- **[FAQ](https://docs.localai.dev/faq)** - Frequently asked questions

## 🐛 Report Issues

Found a bug? Have a feature request?

→ [Open an Issue on GitHub](https://github.com/localai/localai/issues)

## 📖 Contributing

Want to contribute? We'd love your help!

→ [Contributing Guide](../../CONTRIBUTING.md)

## 📄 License

[Apache 2.0 © 2024 LocalAI Contributors](../../LICENSE)

---

**LocalAI** - Making intelligent coding assistance accessible to everyone
