# LocalAI - VS Code AI Assistant

<div align="center">

<img width="1536" height="1024" alt="ChatGPT Image Jan 27, 2026, 04_56_59 PM" src="https://github.com/user-attachments/assets/ba9a2d41-3adc-40ca-8a6a-c3b8b5cd4b62" />



</div>

<h1 align="center">LocalAI - Intelligent AI for Your Code</h1>

<div align="center">

<a target="_blank" href="https://opensource.org/licenses/Apache-2.0" style="background:none">
    <img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" style="height: 22px;" />
</a>
<a target="_blank" href="https://github.com/localai/localai" style="background:none">
    <img src="https://img.shields.io/badge/GitHub-LocalAI-%23000.svg?logo=github&style=flat" style="height: 22px;" />
</a>
<a target="_blank" href="https://marketplace.visualstudio.com/items?itemName=LocalAI.localai" style="background:none">
    <img src="https://img.shields.io/badge/VS%20Code-LocalAI-blue.svg?style=flat&logo=visualstudiocode" style="height: 22px;" />
</a>

<p></p>

<div align="center">

**Powerful AI Assistant for VS Code Development**

**Write code faster with intelligent AI-powered completion, chat, and refactoring—all integrated into your editor**

</div>

## ✨ Core Features

### 🤖 **AI Agent**
- Intelligent multi-step task automation
- Code generation and refactoring
- Context-aware decision making
- Chainable commands for complex workflows

### 💬 **Chat Interface**
- Ask questions in natural language
- Get code explanations and suggestions
- Request specific code modifications
- Continuous conversation history

### ✏️ **Smart Code Editing**
- Select code and describe desired changes
- Inline code modifications with preview
- One-click apply or iterate on suggestions
- Support for multiple file edits

### 🚀 **Intelligent Autocomplete**
- Inline AI-powered suggestions
- Context-aware completions
- Function and API suggestions
- Multi-line code generation

### 🔧 **Advanced Customization**
- Multiple AI model support
- Custom system prompts
- Configurable behavior per language
- Privacy-first local processing options

## 📦 Getting Started

### Installation

#### From VS Code Marketplace
1. Open VS Code
2. Press `Ctrl+Shift+X` (Windows/Linux) or `Cmd+Shift+X` (Mac)
3. Search for **"LocalAI"**
4. Click **Install**

#### Manual Installation (VSIX)
```bash
code --install-extension localai-[version].vsix
```

#### From GitHub
```bash
git clone https://github.com/localai/localai
cd localai/extensions/vscode
npm install
npm run build
code --install-extension ./out/continue-[version].vsix
```

## 📋 System Requirements

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| **VS Code** | 1.70.0 | Latest |
| **Node.js** | 20.19.0 | 20.19.0+ |
| **RAM** | 4 GB | 8 GB+ |
| **Disk Space** | 500 MB | 1 GB+ |
| **OS** | Windows/Mac/Linux | Any |

## 🎯 Quick Usage Guide

### Using Chat
1. Open the Chat panel: `Ctrl+Alt+L` (or click the LocalAI icon)
2. Type your question or describe what you need
3. Press Enter to send
4. Read the response and apply suggestions as needed

### Code Editing with AI
1. Select the code you want to modify
2. Use the "Edit with AI" command: `Ctrl+Alt+E`
3. Describe the changes you want
4. Review and apply the suggestions

### Inline Autocomplete
- Start typing and LocalAI will suggest completions
- Press `Tab` to accept or `Escape` to dismiss
- Customize suggestion behavior in settings

### Running the Agent
- Use `Cmd/Ctrl+K` to open the command palette
- Search for "LocalAI Agent" 
- Describe a multi-step task and let AI handle it

### Keyboard Shortcuts

| Action | Windows/Linux | Mac |
|--------|---------------|-----|
| Open Chat | `Ctrl+Alt+L` | `Cmd+Option+L` |
| Edit Code | `Ctrl+Alt+E` | `Cmd+Option+E` |
| Command Palette | `Ctrl+K` | `Cmd+K` |
| Accept Suggestion | `Tab` | `Tab` |
| Dismiss | `Esc` | `Esc` |

## ⚙️ Configuration

### Basic Setup

Edit `.continue/config.json` in your home directory:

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
  "autoScroll": true,
  "useHistory": true
}
```

### Advanced Configuration

```json
{
  "models": [
    {
      "title": "LocalLLM",
      "provider": "ollama",
      "model": "mistral",
      "apiBase": "http://localhost:11434"
    },
    {
      "title": "Claude",
      "provider": "anthropic",
      "model": "claude-3-opus"
    }
  ],
  "systemPrompts": {
    "global": "You are an expert programmer...",
    "python": "You are a Python specialist...",
    "javascript": "You are a JavaScript expert..."
  },
  "excludePatterns": ["node_modules", ".git", "*.pyc"],
  "temperature": 0.5,
  "topP": 0.9,
  "maxTokens": 8192
}
```

### Supported Providers

- **OpenAI** - GPT-4, GPT-3.5, etc.
- **Anthropic** - Claude models
- **Local** - Ollama, LM Studio
- **Azure** - OpenAI via Azure
- **Hugging Face** - Open source models

## 🔍 Troubleshooting

### Chat Panel Not Showing
```bash
# Reload VS Code
Ctrl+R (Windows/Linux) or Cmd+R (Mac)

# Or restart the extension
Command Palette > Developer: Reload Window
```

### Extension Not Activating
```bash
# Check extension is installed
code --list-extensions | grep -i localai

# Verify VS Code version
code --version

# Should be 1.70.0 or higher
```

### AI Responses Are Slow
- Check internet connection
- Verify API keys are correct
- Monitor system resources (CPU, RAM)
- Check model availability and status

### Commands Not Working
- Open Developer Console: `Ctrl+Shift+I`
- Check for error messages
- Verify extension is activated
- Try restarting VS Code

### Configuration Issues
- Check `.continue/config.json` syntax
- Use VS Code's JSON validator
- Verify API keys have proper permissions
- Test connection to model provider

## 📚 Documentation

- **[Full Documentation](https://docs.localai.dev)** - Complete reference
- **[Configuration Guide](https://docs.localai.dev/config)** - Setup options
- **[API Reference](https://docs.localai.dev/reference)** - Advanced usage
- **[FAQ](https://docs.localai.dev/faq)** - Common questions
- **[Examples](https://docs.localai.dev/examples)** - Usage patterns

## 🤝 Contributing

We welcome contributions! Please see our:

- **[Contributing Guide](./CONTRIBUTING.md)** - How to contribute
- **[Code of Conduct](./CODE_OF_CONDUCT.md)** - Community guidelines  
- **[Developer Setup](./extensions/vscode/README.md)** - Local development

### Ways to Contribute

- 🐛 Report bugs and issues
- 💡 Suggest features and improvements
- 📝 Improve documentation
- 🔧 Submit code fixes and features
- 🌍 Help translate the extension
- 💬 Participate in discussions

## 📞 Support & Community

- **GitHub Issues**: [Report bugs or request features](https://github.com/localai/localai/issues)
- **Email**: support@localai.dev
- **Documentation**: [docs.localai.dev](https://docs.localai.dev)
- **Community**: Join discussions on GitHub

## 🐛 Security

Found a security vulnerability? **Do not** open a public issue.

Please report to: **security@localai.dev**

We take security seriously and will respond promptly.

## 📄 License

[Apache 2.0 © 2024 LocalAI Contributors](./LICENSE)

LocalAI is an open-source project dedicated to making powerful AI assistance accessible to all developers.

---

**Made with ❤️ by the LocalAI community**

[GitHub](https://github.com/localai/localai) • [Issues](https://github.com/localai/localai/issues) • [Discussions](https://github.com/localai/localai/discussions)
