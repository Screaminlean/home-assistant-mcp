# Contributing to Home Assistant MCP Server Integration

Thank you for your interest in contributing to this project! We welcome contributions that help improve GitHub Copilot integration with Home Assistant.

## 🤝 How to Contribute

### Reporting Bugs

If you find a bug, please open an issue with:
- A clear, descriptive title
- Detailed steps to reproduce the issue
- Expected vs. actual behavior
- Your environment details (Home Assistant version, VS Code version, OS)
- Screenshots or error messages if applicable

### Suggesting Enhancements

We welcome feature requests! Please:
- Check existing issues to avoid duplicates
- Describe the feature and its benefits
- Provide examples of how it would work
- Consider implementation complexity

### Contributing Code

1. **Fork the repository** and create a new branch from `main`
2. **Make your changes** following our coding standards
3. **Test thoroughly** with your Home Assistant instance
4. **Submit a pull request** with a clear description

## 🎯 Contributing Prompts

The easiest way to contribute is by adding new prompt templates!

### Creating New Prompts

1. Create a new `.prompt.md` file in `.github/prompts/`
2. Follow this structure:

```markdown
---
agent: 'agent'
tools: ['home-assistant-mcp/ToolName1', 'home-assistant-mcp/ToolName2']
description: 'Brief description of what this prompt does'
---

Your prompt instructions here.
Be specific and clear about what the agent should do.
```

3. **Important**: Always prefix tools with `home-assistant-mcp/`
4. Use descriptive filenames (e.g., `turn_off_all_lights.prompt.md`)
5. Test your prompt with GitHub Copilot before submitting

### Prompt Guidelines

- Keep prompts focused on a single task or workflow
- Use clear, natural language
- Specify required tools in the frontmatter
- Include examples when helpful
- Consider edge cases and error handling

## 💻 Development Setup

### Prerequisites

- Home Assistant instance with MCP server integration
- VS Code with GitHub Copilot extension
- GitHub Copilot subscription

### Environment Setup

1. Clone your fork:
```bash
git clone https://github.com/YOUR_USERNAME/home-assistant-mcp.git
cd home-assistant-mcp
```

2. Set environment variables:
```powershell
# Windows (PowerShell)
$env:HOME_ASSISTANT_DOMAIN = "your-homeassistant-domain.com:8123"
$env:HOME_ASSISTANT_TOKEN = "your-long-lived-access-token"
```

```bash
# Linux/macOS
export HOME_ASSISTANT_DOMAIN="your-homeassistant-domain.com:8123"
export HOME_ASSISTANT_TOKEN="your-long-lived-access-token"
```

3. Open the workspace in VS Code
4. Test your changes with GitHub Copilot Chat

## 📝 Coding Standards

### General Guidelines

- Use clear, descriptive names for files and prompts
- Follow existing project structure
- Keep code and prompts well-documented
- Test all changes with a live Home Assistant instance

### Prompt Standards

- Use Markdown formatting consistently
- Include proper frontmatter
- Provide context-aware instructions
- Handle errors gracefully

### Commit Messages

Write clear commit messages:
- Use present tense ("Add feature" not "Added feature")
- Be specific and descriptive
- Reference issues when applicable ("Fixes #123")

Examples:
```
Add prompt for controlling bedroom lights
Fix issue with media player volume control
Update README with new prompt examples
```

## 🔍 Review Process

1. All contributions require review before merging
2. Automated checks must pass
3. Reviewers may request changes
4. Be responsive to feedback
5. Once approved, maintainers will merge your PR

## 🧪 Testing

### Testing Prompts

1. Open GitHub Copilot Chat (`Ctrl+Alt+I`)
2. Use `#file:` to reference your prompt
3. Verify it works with your Home Assistant setup
4. Test edge cases and error scenarios

### Testing Documentation

- Check all links work correctly
- Verify code examples are accurate
- Ensure formatting renders properly

## 📚 Resources

- [Home Assistant MCP Server Documentation](https://www.home-assistant.io/integrations/mcp_server/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- [Markdown Guide](https://www.markdownguide.org/)

## 🎉 Recognition

Contributors will be added to our README and recognized for their contributions. Thank you for helping improve this project!

## ❓ Questions?

If you have questions about contributing:
- Check existing issues and discussions
- Open a new issue with the "question" label
- Review this guide and the README

## 📜 Code of Conduct

This project adheres to the Contributor Covenant [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

---

**Thank you for contributing!** 🚀
