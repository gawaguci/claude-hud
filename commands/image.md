---
description: Open a file picker dialog to select and attach an image to your Claude conversation
allowed-tools: Read, AskUserQuestion, Bash
---

# Attach Image via File Picker

This command opens a native OS file picker dialog so you can visually browse and select an image file.

## Step 1: Detect Platform

Check the environment context `Platform:` value (do NOT run shell commands for this).

- `darwin` → macOS
- `linux` → Linux
- `win32` → Windows

## Step 2: Open Native File Picker Dialog

Run the appropriate command for the detected platform:

**macOS**:
```bash
osascript -e 'POSIX path of (choose file with prompt "Select an image" of type {"public.image"})'
```

**Linux** (try zenity first, fallback to kdialog):
```bash
if command -v zenity &>/dev/null; then
  zenity --file-selection --title="Select an image" \
    --file-filter="Images (png jpg jpeg gif webp bmp svg)|*.png *.jpg *.jpeg *.gif *.webp *.bmp *.svg" \
    --file-filter="All files|*"
elif command -v kdialog &>/dev/null; then
  kdialog --getopenfilename "$HOME" "*.png *.jpg *.jpeg *.gif *.webp *.bmp *.svg|Images"
else
  echo "NO_DIALOG"
fi
```

**Windows** (PowerShell):
```bash
powershell -Command "
Add-Type -AssemblyName System.Windows.Forms;
\$dialog = New-Object System.Windows.Forms.OpenFileDialog;
\$dialog.Title = 'Select an image';
\$dialog.Filter = 'Image files (*.png;*.jpg;*.jpeg;*.gif;*.webp;*.bmp)|*.png;*.jpg;*.jpeg;*.gif;*.webp;*.bmp|All files (*.*)|*.*';
if (\$dialog.ShowDialog() -eq 'OK') { \$dialog.FileName } else { 'CANCELLED' }
"
```

## Step 3: Handle Dialog Result

Capture the output of the command (the selected file path):

- **If output is empty or `CANCELLED`**: Say "Image selection cancelled." and stop.
- **If output is `NO_DIALOG`** (Linux only, no dialog tool available): Fall back to AskUserQuestion asking the user to manually enter the image path.
- **If output is a valid path**: Trim whitespace/newlines from the path, then proceed to Step 4.

## Step 4: Load and Attach the Image

Use the Read tool to load the image from the selected path.

Then say: "Image attached! What would you like to know about this image?"

## Error Handling

- **File not found / permission denied**: "Could not open the file. Please check that the file exists and you have permission to read it."
- **Unsupported format**: "That file type is not supported. Please select a PNG, JPG, GIF, or WEBP image."
