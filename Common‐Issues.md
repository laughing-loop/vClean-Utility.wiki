# Common Issues

Top 10 problems and quick solutions.

---

## 1. Windows SmartScreen Blocks Application

**Problem:** "Windows protected your PC" warning appears

**Solution:**
1. Click **"More info"**
2. Click **"Run anyway"**

**Why:** Unsigned executables trigger SmartScreen. We're working on code signing.

---

## 2. Antivirus Flags as Malware

**Problem:** Antivirus quarantines or blocks VClean-Launcher.exe

**Solution:**
1. Add exception in your antivirus
2. Restore from quarantine
3. Verify file hash matches official release

**Why:** PS2EXE compiled executables sometimes trigger false positives.

---

## 3. Application Won't Start

**Problem:** Double-clicking does nothing or shows error

**Solutions:**
- ✅ Run as Administrator (right-click → "Run as administrator")
- ✅ Check Windows version (requires Windows 10/11 64-bit)
- ✅ Verify 2GB+ RAM available

---

## 4. "Access Denied" Errors

**Problem:** Cleaning fails with access denied messages

**Solution:**
- ✅ Always run as Administrator
- ✅ Close all applications before cleaning
- ✅ Restart computer if issue persists

---

## 5. Cleaning Very Slow

**Problem:** Operations take much longer than expected

**Solutions:**
- Use **Quick Clean** instead of Deep Clean
- Close other applications
- Temporarily disable antivirus during cleaning
- Check if drive is HDD (slower than SSD)

---

## 6. Theme Not Switching

**Problem:** Dark/Light theme doesn't change

**Solution:**
- Close and reopen V-Clean Enterprise
- Theme changes require restart

---

## 7. Update Checker Says "No Internet"

**Problem:** Cannot check for updates

**Solutions:**
- ✅ Check internet connection
- ✅ Check if firewall is blocking the app
- ✅ Try again later (GitHub API may be down)
- ✅ Manual check: Visit https://github.com/laughing-loop/vClean-Utility/releases

---

## 8. MSI Installation Fails

**Problem:** MSI installer fails or rolls back

**Solutions:**
1. Run as Administrator
2. Check Event Viewer for errors:
   ```
   Windows Logs → Application → Look for MsiInstaller errors
   ```
3. Clean previous installation:
   ```cmd
   msiexec /x {ProductCode} /quiet
   ```

---

## 9. Virus Scanner Finds Nothing

**Problem:** Scanner completes but finds no threats

**Possible Reasons:**
- ✅ Drive is actually clean (good!)
- ✅ V-Clean detects common threats only (use full antivirus for comprehensive scan)
- ✅ Wrong drive selected (verify in dropdown)

---

## 10. Progress Bar Stuck

**Problem:** Progress bar doesn't move

**Solutions:**
- Wait longer (some operations take time)
- Check Task Manager - is V-Clean using CPU?
- If frozen for 5+ minutes, click "Stop" button
- Close and restart application

---

## Quick Fixes Checklist

Before reporting an issue, try these:

- [ ] Run as Administrator
- [ ] Close all other applications
- [ ] Restart computer
- [ ] Check Windows version (10/11 64-bit)
- [ ] Verify 2GB+ RAM available
- [ ] Disable antivirus temporarily
- [ ] Try Quick Clean instead of Deep Clean
- [ ] Check internet connection (for updates)

---

## Still Having Problems?

### Check Full Troubleshooting Guide
**Link:** https://laughing-loop.github.io/vClean-Docs/troubleshooting

Includes:
- Advanced troubleshooting steps
- Error message explanations
- Safe Mode cleaning
- Log collection for bug reports

### Report a Bug
**Link:** https://github.com/laughing-loop/vClean-Utility/issues

**Include:**
- Windows version
- V-Clean version
- Steps to reproduce
- Error messages
- Screenshots (if applicable)

---

## FAQ

**Q: Is V-Clean safe?**  
A: Yes. It's open source (MIT License) with no telemetry or data collection.

**Q: Will it delete my files?**  
A: No. It only removes temporary files, cache, and known malware. Personal files are never touched.

**Q: Do I need antivirus software?**  
A: Yes. V-Clean detects common USB threats but is not a replacement for full antivirus software.

**Q: Can I use it on Windows 7/8?**  
A: No. Requires Windows 10/11 (64-bit).

**Q: Is it really free?**  
A: Yes. Free for personal and commercial use (MIT License).

---

**More Questions?** See [Full FAQ](https://laughing-loop.github.io/vClean-Docs/faq)
