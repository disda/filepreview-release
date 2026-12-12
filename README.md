# FilePreview

**FilePreview** lets you preview Word, Excel, PowerPoint, PDF, Markdown, code, and image files directly in the Windows File Explorer Preview Pane. It renders previews locally and works without Microsoft Office or Adobe Reader.

This is the official public repository for FilePreview releases, release notes, bug reports, and feature requests.

## Download

- [Microsoft Store](https://apps.microsoft.com/detail/9p78zwp98d4q) provides Store-managed installation and updates.
- [Desktop edition](https://filepreview.app/#download) supports macro-enabled Office formats (`.docm`, `.xlsm`, `.pptm`) and custom text and code extensions.

Microsoft Store purchases and desktop licenses are managed separately and do not transfer between editions.

## Supported formats

- **Office** — `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`
- **Documents** — `.pdf`, `.md`, `.markdown`, `.txt`
- **Code and configuration** — `.py`, `.js`, `.ts`, `.cpp`, `.cs`, `.java`, `.go`, `.rs`, `.ps1`, `.json`, `.yaml`, and more
- **Images** — `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.svg`, `.bmp`, `.tif`, `.tiff`, `.ico`

The format manager shows which preview handler is active for each file type and lets you enable formats or undo changes.

## Privacy

Previews are rendered offline on your Windows PC. The files you preview, their names, and their paths stay on your device. FilePreview uses the standard Windows Shell Preview Handler interface (`IPreviewHandler`) in the existing File Explorer Preview Pane.

In builds with the usage statistics switch, open **FilePreview Settings → Privacy** to stop automatic reporting. The [Privacy Policy](https://filepreview.app/privacy/) describes what the app sends and how to turn it off.

## Feedback

Search [existing issues](https://github.com/disda/filepreview-release/issues) before reporting a bug or requesting a feature. For bug reports, include your FilePreview version, edition, Windows version, and the affected file extension. For private feedback or license questions, use the [online feedback form](https://filepreview.app/feedback/).

[Official website](https://filepreview.app) · [Interactive demo](https://filepreview.app/demo/) · [Changelog](CHANGELOG.md) · [Terms of Service](https://filepreview.app/terms/) · [Refund Policy](https://filepreview.app/refund/)
