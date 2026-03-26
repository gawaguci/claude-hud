---
description: Attach an image to your Claude conversation
allowed-tools: Read, AskUserQuestion, WebFetch, Bash
---

# Attach Image

This command helps you attach an image to your Claude conversation so you can ask questions about it.

## Step 1: Choose Image Source

Use AskUserQuestion:
- header: "Attach Image"
- question: "How would you like to attach an image?"
- multiSelect: false
- options:
  - "Local file path" - Load an image file from your computer
  - "URL" - Load an image from a web URL
  - "Clipboard (paste path)" - Paste a file path from clipboard

## Step 2: Get Image Input

**If "Local file path" or "Clipboard (paste path)"**:

Use AskUserQuestion:
- header: "Image File Path"
- question: "Enter the full path to your image file (e.g. /home/user/photo.png or ~/Desktop/image.jpg):"

Then expand `~` to the home directory if present:
```bash
echo ~/
```

Use the Read tool to load the image from the resolved path.

Supported formats: PNG, JPG/JPEG, GIF, WEBP, BMP, SVG

**If "URL"**:

Use AskUserQuestion:
- header: "Image URL"
- question: "Enter the image URL:"

Then use WebFetch to load the image from the URL.

## Step 3: Confirm & Display

After loading the image:
1. Display the image inline in the conversation
2. Say: "Image attached! What would you like to know about this image?"

## Error Handling

- **File not found**: "Could not find the file at that path. Please check the path and try again."
- **Unsupported format**: "That file type is not supported. Please use PNG, JPG, GIF, or WEBP."
- **URL fetch failed**: "Could not load the image from that URL. Please check the URL and try again."
- **User cancels (Esc)**: Say "Image attachment cancelled."
