# Taotao Image Paste · 桃桃图片粘贴助手

**Copy an image in your browser, switch to an open folder, and press <kbd>Ctrl</kbd> + <kbd>V</kbd> to save a PNG.**

![Three illustrated steps showing Copy image in a browser, a PNG prepared by Taotao, and Ctrl + V in File Explorer.](workflow.png)

When sorting images into folders, the destination is often already open in File Explorer. Opening a Save As dialog for every image means finding that same folder all over again. Taotao turns the copied image into a file that Explorer can paste directly.

**Version 1.0** · Windows 10 and 11 (x64) · Portable desktop utility

## From browser to folder

1. Open the full-size image in Chrome or Edge. Right-click and choose **Copy image**.
2. Taotao prepares a temporary PNG in the background. The helper can stay in the system tray.
3. Click an empty area in the destination folder and press <kbd>Ctrl</kbd> + <kbd>V</kbd>. Each new copy gets its own filename.

If automatic detection misses an image, **Process current image** handles it manually. **Save as** lets you choose a filename and destination.

## Design decisions

| Challenge | How Taotao handles it |
| --- | --- |
| A browser copies image data, while Explorer expects a file. | The helper adds a Windows file-drop entry to the clipboard alongside the image. |
| Different browsers supply different image formats. | Taotao preserves valid PNG data when available and uses Windows Imaging Component to encode supported bitmap formats. |
| A second copy can arrive while the first image is being prepared. | Before updating the clipboard, the helper checks that the clipboard sequence and owner still match. |
| Temporary images can accumulate. | After the clipboard changes, the previous temporary file is normally removed within about 30 seconds. Files pasted into destination folders are kept. |

## Privacy and limitations

Processing stays on the computer. The helper skips plain text and files already copied in Explorer. It requires no administrator access, makes no network requests, and can be paused.

The output uses the pixels supplied by the browser. Copying a thumbnail gives you a thumbnail. Open the full-size image first when resolution matters.

## Verification

The project includes tests for PNG integrity, bitmap conversion, clipboard changes, and pasting through the Windows shell in an isolated environment.

---

This repository showcases the workflow and design. The application source and executable remain private.
