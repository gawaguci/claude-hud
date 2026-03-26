---
description: Open a file picker dialog to select and attach an image to your Claude conversation
allowed-tools: Read, AskUserQuestion, Bash
---

# Attach Image via File Picker

This command opens a native OS file picker dialog so you can visually browse and select an image file.

## Step 1: Detect Environment

Run this to detect the environment:
```bash
if grep -qi microsoft /proc/version 2>/dev/null; then
  echo "WSL"
elif [[ "$OSTYPE" == "darwin"* ]]; then
  echo "MACOS"
else
  echo "LINUX"
fi
```

## Step 2: Open Native File Picker Dialog

**If WSL** (Windows Subsystem for Linux — Windows PowerShell is accessible via `powershell.exe`):
```bash
powershell.exe -Command "
Add-Type -AssemblyName System.Windows.Forms;
\$dialog = New-Object System.Windows.Forms.OpenFileDialog;
\$dialog.Title = 'Select an image';
\$dialog.Filter = 'Image files (*.png;*.jpg;*.jpeg;*.gif;*.webp;*.bmp)|*.png;*.jpg;*.jpeg;*.gif;*.webp;*.bmp|All files (*.*)|*.*';
if (\$dialog.ShowDialog() -eq 'OK') { \$dialog.FileName } else { 'CANCELLED' }
" 2>/dev/null | tr -d '\r'
```

Note: The path returned from `powershell.exe` in WSL is a Windows path (e.g. `C:\Users\...\image.png`). Convert it to a WSL path:
```bash
WINPATH="<the returned path>"
wslpath "$WINPATH"
```

**If macOS**:
```bash
osascript -e 'POSIX path of (choose file with prompt "Select an image" of type {"public.image"})'
```

**If Linux** (native, try zenity first then kdialog):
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
- **If output is `NO_DIALOG`**: Use AskUserQuestion to ask the user to manually enter the image path.
- **If output is a valid path**: Trim whitespace/newlines, then proceed to Step 4.

## Step 4: Load and Attach the Image

Use the Read tool to load the image from the resolved path.

Then say: "Image attached! What would you like to know about this image?"

## Error Handling

- **File not found / permission denied**: "Could not open the file at that path."
- **Unsupported format**: "Please select a PNG, JPG, GIF, or WEBP image."
