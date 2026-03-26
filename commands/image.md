---
description: Open a file picker dialog to select and attach an image to your Claude conversation
allowed-tools: Read, AskUserQuestion, Bash
---

# Attach Image via File Picker

This command opens a native OS file picker dialog so you can visually browse and select an image file.

## Step 1: Detect Platform and Shell

**IMPORTANT**: Use the environment context values (`Platform:` and `Shell:`), not `uname -s` or ad-hoc checks.

| Platform | Shell | Environment |
|----------|-------|-------------|
| `darwin` | any | macOS |
| `linux` | any | Check for WSL (Step 1a) |
| `win32` | `bash` (Git Bash, MSYS2) | Windows Native via bash |
| `win32` | `powershell`, `pwsh`, or `cmd` | Windows Native via PowerShell |

### Step 1a: WSL check (only if Platform is `linux`)
```bash
grep -qi microsoft /proc/version 2>/dev/null && echo "WSL" || echo "LINUX"
```

## Step 2: Open Native File Picker Dialog

**macOS** (`Platform: darwin`):
```bash
osascript -e 'POSIX path of (choose file with prompt "Select an image" of type {"public.image"})'
```

**WSL** (Linux platform, `/proc/version` contains "microsoft"):
```bash
powershell.exe -Command "
Add-Type -AssemblyName System.Windows.Forms;
\$dialog = New-Object System.Windows.Forms.OpenFileDialog;
\$dialog.Title = 'Select an image';
\$dialog.Filter = 'Image files (*.png;*.jpg;*.jpeg;*.gif;*.webp;*.bmp)|*.png;*.jpg;*.jpeg;*.gif;*.webp;*.bmp|All files (*.*)|*.*';
if (\$dialog.ShowDialog() -eq 'OK') { \$dialog.FileName } else { 'CANCELLED' }
" 2>/dev/null | tr -d '\r'
```
Then convert the returned Windows path to WSL path:
```bash
wslpath "C:\Users\..."
```

**Windows Native — bash shell** (`Platform: win32`, `Shell: bash`):
```bash
powershell -Command "
Add-Type -AssemblyName System.Windows.Forms;
\$dialog = New-Object System.Windows.Forms.OpenFileDialog;
\$dialog.Title = 'Select an image';
\$dialog.Filter = 'Image files (*.png;*.jpg;*.jpeg;*.gif;*.webp;*.bmp)|*.png;*.jpg;*.jpeg;*.gif;*.webp;*.bmp|All files (*.*)|*.*';
if (\$dialog.ShowDialog() -eq 'OK') { \$dialog.FileName } else { 'CANCELLED' }
" 2>/dev/null | tr -d '\r'
```

**Windows Native — PowerShell shell** (`Platform: win32`, `Shell: powershell` or `pwsh`):
```bash
Add-Type -AssemblyName System.Windows.Forms
$dialog = New-Object System.Windows.Forms.OpenFileDialog
$dialog.Title = 'Select an image'
$dialog.Filter = 'Image files (*.png;*.jpg;*.jpeg;*.gif;*.webp;*.bmp)|*.png;*.jpg;*.jpeg;*.gif;*.webp;*.bmp|All files (*.*)|*.*'
if ($dialog.ShowDialog() -eq 'OK') { $dialog.FileName } else { 'CANCELLED' }
```

**Native Linux** (Platform: `linux`, not WSL, try zenity then kdialog):
```bash
if command -v zenity &>/dev/null; then
  zenity --file-selection --title="Select an image" \
    --file-filter="Images|*.png *.jpg *.jpeg *.gif *.webp *.bmp *.svg"
elif command -v kdialog &>/dev/null; then
  kdialog --getopenfilename "$HOME" "*.png *.jpg *.jpeg *.gif *.webp *.bmp *.svg|Images"
else
  echo "NO_DIALOG"
fi
```

## Step 3: Handle Dialog Result

- **If output is empty or `CANCELLED`**: Say "Image selection cancelled." and stop.
- **If output is `NO_DIALOG`**: Use AskUserQuestion to ask the user to manually enter the image path instead.
- **If output is a valid path**: Trim whitespace/newlines, then proceed to Step 4.

## Step 4: Load and Attach the Image

Use the Read tool to load the image from the resolved path.

Then say: "Image attached! What would you like to know about this image?"

## Error Handling

- **File not found / permission denied**: "Could not open the file at that path."
- **Unsupported format**: "Please select a PNG, JPG, GIF, or WEBP image."
