# Security Policy

## Reporting Security Vulnerabilities

If you discover a security vulnerability in OpenClaw, please **DO NOT** create a public GitHub issue. Instead, please follow these steps:

### Responsible Disclosure

1. **Email**: Send a detailed report to the project maintainers with:
   - Description of the vulnerability
   - Affected components/versions
   - Steps to reproduce
   - Potential impact
   - Suggested fixes (if any)

2. **Timeline**:
   - We will acknowledge your report within 48 hours
   - We aim to provide a fix within 30 days
   - We will coordinate disclosure with you

3. **Recognition**:
   - We will credit you in the security advisory (unless you prefer anonymity)
   - Include your GitHub handle or name in the fix commit

## Security Standards

This project maintains the following security practices:

### Automated Security Scanning
- **CodeQL**: Static analysis for C++ code vulnerabilities
- **OWASP Dependency Check**: Vulnerability scanning for dependencies
- **Secret Scanning**: Detection of hardcoded credentials (TruffleHog)
- **SAST (Static Application Security Testing)**:
  - cppcheck: Comprehensive C++ analysis
  - clang-tidy: C++ linter with security checks
- **Memory Safety**: AddressSanitizer and UndefinedBehaviorSanitizer
- **License Compliance**: FOSSA scans for license issues

### CI/CD Integration
All security checks run automatically on:
- Every push to main/master/develop branches
- Every pull request
- Weekly scheduled scans

### Known Issues & Mitigations

See [SECURITY_AUDIT.md](./SECURITY_AUDIT.md) for detailed security audit results and remediation roadmap.

## Security Best Practices

### For Contributors
- Run local security checks before submitting PRs
- Never commit credentials, API keys, or secrets
- Use secure coding practices for C++ development
- Validate all external input
- Use smart pointers instead of raw pointers
- Avoid deprecated unsafe functions

### For Users/Developers
- Keep your version updated with latest security patches
- Review security advisories in this repository
- Report suspicious behavior or crashes
- Use the game in a sandboxed environment if processing untrusted asset files

## Security Advisory History

| CVE/Advisory | Date | Severity | Status |
|---|---|---|---|
| (None published yet) | - | - | - |

## Related Documentation

- [Security Audit Report](./SECURITY_AUDIT.md)
- [Contributing Guidelines](./CONTRIBUTING.md)
- [Code of Conduct](./CODE_OF_CONDUCT.md)

---

**Last Updated**: 2024
**Policy Version**: 1.0
