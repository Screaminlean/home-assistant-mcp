# Security Policy

## 🔒 Reporting Security Vulnerabilities

We take the security of Home Assistant MCP Server Integration seriously. If you discover a security vulnerability, we appreciate your help in disclosing it to us responsibly.

### How to Report

**Please DO NOT report security vulnerabilities through public GitHub issues.**

Instead, please report security vulnerabilities by:

1. **Creating a private security advisory** on GitHub:
   - Go to the [Security tab](../../security/advisories)
   - Click "Report a vulnerability"
   - Fill in the details

2. **What to include in your report:**
   - Type of vulnerability
   - Affected versions
   - Step-by-step instructions to reproduce
   - Potential impact
   - Suggested fix (if you have one)

### Response Timeline

- You should receive an initial response within **48 hours**
- We will keep you informed about our progress
- Once fixed, we will coordinate disclosure timing with you

## 🛡️ Security Best Practices

### For Users

When using this integration, follow these security practices:

#### 1. Protect Your Access Tokens

- **Never commit** your Home Assistant access tokens to version control
- Use environment variables for all sensitive configuration
- Regularly rotate your long-lived access tokens
- Limit token permissions to only what's needed

#### 2. Secure Your Home Assistant Instance

- **Use HTTPS** for production deployments
- Enable **authentication** on your Home Assistant instance
- Keep Home Assistant **up to date** with the latest security patches
- Use **strong passwords** for your Home Assistant accounts
- Enable **two-factor authentication** when available

#### 3. Network Security

- **Restrict access** to your Home Assistant instance to trusted networks
- Use a **VPN** when accessing remotely
- Consider using **Home Assistant Cloud** (Nabu Casa) for secure remote access
- Never expose your Home Assistant instance directly to the internet without proper security

#### 4. VS Code Security

- Only install VS Code extensions from trusted sources
- Keep VS Code and extensions updated
- Review permissions requested by extensions
- Use workspace-specific settings when possible

### For Contributors

#### Code Security

- Review all code changes for potential security issues
- Never expose sensitive data in logs or error messages
- Validate all user inputs
- Follow the principle of least privilege
- Use secure coding practices

#### Dependencies

- Keep dependencies up to date
- Review security advisories for dependencies
- Use tools to scan for known vulnerabilities
- Document any security considerations in PRs

## 🔍 Security Considerations

### Token Security

Long-lived access tokens provide full access to your Home Assistant instance. Treat them like passwords:

- Store tokens in environment variables, not in code
- Use `.gitignore` to exclude files containing sensitive data
- Be cautious when sharing screenshots or logs
- Revoke tokens immediately if compromised

### MCP Server Communication

- The MCP server connection uses HTTP/HTTPS
- All requests include the access token in headers
- Ensure your Home Assistant domain uses HTTPS in production
- Monitor your Home Assistant logs for suspicious activity

### Smart Home Device Access

This integration can control devices in your smart home:

- Review what devices are accessible
- Be cautious when executing prompts from untrusted sources
- Monitor automation logs for unexpected activity
- Use Home Assistant's permission system appropriately

## 📋 Supported Versions

We support security updates for:

| Version | Supported          |
| ------- | ------------------ |
| Latest  | ✅ Yes             |
| Older   | ❌ No              |

We recommend always using the latest version.

## 🔄 Security Updates

- Security fixes are released as soon as possible
- Critical vulnerabilities are prioritized immediately
- Security updates are clearly marked in release notes
- Users are notified through GitHub security advisories

## 📚 Additional Resources

- [Home Assistant Security Documentation](https://www.home-assistant.io/docs/configuration/securing/)
- [GitHub Security Best Practices](https://docs.github.com/en/code-security)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [VS Code Security](https://code.visualstudio.com/docs/editor/workspace-trust)

## 🙏 Acknowledgments

We appreciate the security research community for helping keep this project secure. Security researchers who responsibly disclose vulnerabilities will be acknowledged (with their permission) in our security advisories and release notes.

---

**Thank you for helping keep Home Assistant MCP Server Integration and our users safe!** 🛡️
