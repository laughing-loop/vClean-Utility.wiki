# Command Line Reference

Automate V-Clean Enterprise with command-line options.

---

## Basic Usage

```powershell
# Run with default GUI
.\VClean-Launcher.exe

# Run PowerShell script directly
.\VClean-GUI-V3.ps1
```

---

## Command Line Arguments

### Silent Mode
```powershell
# Run without GUI (planned for future release)
.\VClean-Launcher.exe /silent /profile:quick
```

**Note:** Silent mode is planned for v3.1.0. Currently, all operations require GUI.

---

## PowerShell Automation

### Run Specific Cleaning Profile

```powershell
# Import the GUI script as module
. .\VClean-GUI-V3.ps1

# Call specific functions
Invoke-QuickClean -Drive "C:"
Invoke-StandardClean -Drive "E:"
Invoke-DeepClean -Drive "C:"
```

### Scheduled Task Example

```powershell
# Create scheduled task for weekly cleaning
$Action = New-ScheduledTaskAction -Execute "PowerShell.exe" `
    -Argument "-NoProfile -ExecutionPolicy Bypass -File `"C:\Path\To\VClean-GUI-V3.ps1`""

$Trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Sunday -At 2am

$Settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries

Register-ScheduledTask -TaskName "VClean Weekly" `
    -Action $Action `
    -Trigger $Trigger `
    -Settings $Settings `
    -RunLevel Highest `
    -Description "Weekly system cleaning with V-Clean Enterprise"
```

---

## MSI Silent Installation

### Install Silently
```cmd
msiexec /i VClean-Enterprise-Setup.msi /quiet
```

### Install with Log
```cmd
msiexec /i VClean-Enterprise-Setup.msi /quiet /l*v install.log
```

### Uninstall Silently
```cmd
msiexec /x VClean-Enterprise-Setup.msi /quiet
```

### Install to Custom Location
```cmd
msiexec /i VClean-Enterprise-Setup.msi /quiet INSTALLFOLDER="C:\CustomPath\VClean"
```

---

## Group Policy Deployment

### Deploy via GPO

1. **Copy MSI to network share**
   ```
   \\server\share\VClean-Enterprise-Setup.msi
   ```

2. **Open Group Policy Management**
   - Computer Configuration → Policies → Software Settings → Software Installation

3. **Add Package**
   - Right-click → New → Package
   - Select MSI file
   - Choose "Assigned" deployment

4. **Apply GPO**
   - Link to target OU
   - Run `gpupdate /force` on clients

---

## Scripting Examples

### Check if V-Clean is Installed

```powershell
$Installed = Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* |
    Where-Object { $_.DisplayName -like "*V-Clean*" }

if ($Installed) {
    Write-Host "V-Clean Enterprise $($Installed.DisplayVersion) is installed"
} else {
    Write-Host "V-Clean Enterprise is not installed"
}
```

### Get V-Clean Version

```powershell
$VCleanPath = "C:\Program Files\V-Clean Enterprise\VClean-Launcher.exe"
if (Test-Path $VCleanPath) {
    $Version = (Get-Item $VCleanPath).VersionInfo.FileVersion
    Write-Host "Version: $Version"
}
```

### Automated Cleaning Script

```powershell
# automated-clean.ps1
param(
    [string]$Drive = "C:",
    [ValidateSet("Quick","Standard","Deep")]
    [string]$Profile = "Quick"
)

$VCleanScript = "C:\Program Files\V-Clean Enterprise\VClean-GUI-V3.ps1"

if (Test-Path $VCleanScript) {
    # Source the script
    . $VCleanScript
    
    # Run cleaning based on profile
    switch ($Profile) {
        "Quick"    { Invoke-QuickClean -Drive $Drive }
        "Standard" { Invoke-StandardClean -Drive $Drive }
        "Deep"     { Invoke-DeepClean -Drive $Drive }
    }
    
    Write-Host "Cleaning complete!"
} else {
    Write-Error "V-Clean Enterprise not found"
}
```

**Usage:**
```powershell
.\automated-clean.ps1 -Drive "C:" -Profile "Standard"
```

---

## Environment Variables

V-Clean Enterprise respects these environment variables:

```powershell
# Temp folder location
$env:TEMP
$env:TMP

# User profile
$env:USERPROFILE

# Program Files
$env:ProgramFiles
```

---

## Exit Codes

| Code | Meaning |
|:-----|:--------|
| 0 | Success |
| 1 | General error |
| 2 | Access denied |
| 3 | Invalid parameters |
| 4 | Drive not found |

**Note:** Exit codes are planned for v3.1.0 with silent mode support.

---

## Advanced Usage

### Run as Different User

```powershell
Start-Process "VClean-Launcher.exe" -Credential (Get-Credential) -Verb RunAs
```

### Run from Network Share

```powershell
# Map network drive
net use Z: \\server\share

# Run V-Clean
Z:\VClean-Launcher.exe
```

### Batch Script Example

```batch
@echo off
REM automated-clean.bat

echo Starting V-Clean Enterprise...

REM Run V-Clean with PowerShell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Program Files\V-Clean Enterprise\VClean-GUI-V3.ps1"

echo Cleaning complete!
pause
```

---

## Logging

### Export Log Programmatically

```powershell
# Logs are displayed in GUI console
# Use File → Export Log to save

# Or redirect PowerShell output
.\VClean-GUI-V3.ps1 *> vclean-log.txt
```

---

## Coming in v3.1.0

Planned command-line features:

- `/silent` - Run without GUI
- `/profile:<name>` - Specify cleaning profile
- `/drive:<letter>` - Target drive
- `/log:<path>` - Log file location
- `/norestart` - Don't prompt for restart
- Exit codes for automation

---

## Need Help?

- **Full Documentation:** https://laughing-loop.github.io/vClean-Docs/
- **Report Issues:** https://github.com/laughing-loop/vClean-Utility/issues
- **Feature Requests:** https://github.com/laughing-loop/vClean-Utility/discussions

---

**More Examples?** Check the [GitHub Repository](https://github.com/laughing-loop/vClean-Utility)
