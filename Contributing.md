# Contributing to V-Clean Enterprise

Thank you for your interest in contributing! 🎉

---

## Ways to Contribute

### 1. Report Bugs 🐛
Found a bug? Help us fix it!

**How:**
1. Check [existing issues](https://github.com/laughing-loop/vClean-Utility/issues)
2. If not reported, [create new issue](https://github.com/laughing-loop/vClean-Utility/issues/new)
3. Include:
   - Windows version
   - V-Clean version
   - Steps to reproduce
   - Error messages
   - Screenshots (if applicable)

### 2. Suggest Features 💡
Have an idea? We'd love to hear it!

**How:**
1. Check [discussions](https://github.com/laughing-loop/vClean-Utility/discussions)
2. Create new discussion with "Feature Request" category
3. Describe:
   - What feature you want
   - Why it's useful
   - How it should work

### 3. Improve Documentation 📚
Help make docs better!

**What to improve:**
- Fix typos or unclear explanations
- Add examples
- Translate to other languages
- Update screenshots

**How:**
- Documentation site: [vClean-Docs repository](https://github.com/laughing-loop/vClean-Docs)
- Wiki: Edit pages directly (requires GitHub account)

### 4. Submit Code 💻
Want to code? Awesome!

**See:** [Development Guide](#development-guide) below

---

## Development Guide

### Prerequisites

- Windows 10/11 (64-bit)
- PowerShell 5.1+
- PS2EXE module
- WiX Toolset 3.11 (for MSI)
- Git
- Code editor (VS Code recommended)

### Setup Development Environment

```powershell
# 1. Clone repository
git clone https://github.com/laughing-loop/vClean-Utility.git
cd vClean-Utility

# 2. Install PS2EXE
Install-Module -Name ps2exe -Force -Scope CurrentUser

# 3. Download WiX Toolset
# https://wixtoolset.org/releases/

# 4. Open in VS Code
code .
```

### Project Structure

```
vClean-Utility/
├── VClean-Launcher.exe       # Compiled executable
├── VClean-Enterprise-Setup.msi  # MSI installer
├── README.md                 # Public readme
├── LICENSE                   # MIT License
├── CODE_SIGNING_POLICY.md    # Signing policy
└── screenshots/              # App screenshots
```

**Note:** Source code is in private `vClean-BundlePack` repository.

### Making Changes

1. **Fork the repository**
   - Click "Fork" on GitHub

2. **Create a branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Follow existing code style
   - Add comments for complex logic
   - Test thoroughly

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "Add: Brief description of changes"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create Pull Request**
   - Go to original repository
   - Click "New Pull Request"
   - Select your branch
   - Describe your changes

### Commit Message Format

```
Type: Brief description

Detailed explanation (if needed)

Fixes #issue_number
```

**Types:**
- `Add:` - New feature
- `Fix:` - Bug fix
- `Update:` - Update existing feature
- `Docs:` - Documentation changes
- `Style:` - Code style changes
- `Refactor:` - Code refactoring
- `Test:` - Add or update tests

**Examples:**
```
Add: Built-in update checker using GitHub API

Implements automatic update checking from GitHub releases.
Users can check for updates via Help menu.

Fixes #42
```

---

## Code Style Guidelines

### PowerShell

```powershell
# Use PascalCase for functions
function Invoke-CleanOperation {
    param(
        [string]$Drive,
        [switch]$Force
    )
    
    # Use descriptive variable names
    $TempFilesPath = "$env:TEMP\*"
    
    # Add comments for complex logic
    # Remove temporary files older than 7 days
    Get-ChildItem $TempFilesPath | Where-Object {
        $_.LastWriteTime -lt (Get-Date).AddDays(-7)
    } | Remove-Item -Force -Recurse
}

# Use approved verbs
# Get, Set, New, Remove, Invoke, etc.
```

### Documentation

```markdown
# Use clear headings

## Subsections

- Use bullet points for lists
- Keep lines under 100 characters
- Add code blocks with language tags

```powershell
# Code example
Write-Host "Hello World"
```
```

---

## Testing

### Before Submitting PR

- [ ] Test on Windows 10 (64-bit)
- [ ] Test on Windows 11 (64-bit)
- [ ] Test all affected features
- [ ] Check for errors in console
- [ ] Verify no files are corrupted
- [ ] Test with both dark and light themes

### Test Checklist

```powershell
# 1. Build executable
.\Build-Launcher.ps1

# 2. Run tests
.\VClean-Launcher.exe

# 3. Test each feature
# - Quick Clean
# - Standard Clean
# - Deep Clean
# - Virus Scanner
# - Shortcut Virus Cleaner
# - Update Checker
# - Export Log
# - Theme Switching
```

---

## Pull Request Process

1. **Ensure PR description is clear**
   - What changes were made
   - Why changes were made
   - How to test changes

2. **Link related issues**
   - Use "Fixes #123" or "Closes #123"

3. **Wait for review**
   - Maintainers will review your PR
   - May request changes
   - Be patient and responsive

4. **Address feedback**
   - Make requested changes
   - Push updates to same branch

5. **PR gets merged!**
   - Your contribution is now part of V-Clean
   - Thank you! 🎉

---

## Code of Conduct

### Be Respectful
- Treat everyone with respect
- No harassment or discrimination
- Be constructive in feedback

### Be Professional
- Keep discussions on-topic
- No spam or self-promotion
- Follow GitHub's terms of service

### Be Helpful
- Help other contributors
- Share knowledge
- Encourage newcomers

---

## Recognition

Contributors are recognized in:
- GitHub contributors page
- Release notes
- Credits section (planned)

---

## Questions?

- **General Questions:** [GitHub Discussions](https://github.com/laughing-loop/vClean-Utility/discussions)
- **Bug Reports:** [GitHub Issues](https://github.com/laughing-loop/vClean-Utility/issues)
- **Documentation:** https://laughing-loop.github.io/vClean-Docs/

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Thank you for contributing to V-Clean Enterprise!** 🙏
