# ViewHover

English · [Русский](README-RU.md)

A lightweight, hover-based file preview utility for Windows. Designed for artists and developers who browse large collections of media and 3D assets.

## [⬇ Download ViewHover 7.0.8](https://github.com/QwertNikol/ViewHover/releases/download/v7.0.8/ViewHover-7.0.8-Portable.zip)

### Features

- Hover previews in Windows File Explorer and File Pilot, with optional Explorer preview-pane integration.
- Images, PSD, ICO, GIF, video, audio, text, archives and PureRef boards.
- GPU-accelerated 3D previews for FBX, OBJ, BLEND and supported ZBrush ZTL files.
- FBX skeletal animation, Unreal and Mixamo mannequin previews, adjustable skeleton colors and a 60 FPS preview rate.
- Interactive timelines, audio waveforms, image channels, model statistics, camera orbit and wireframe.
- Compact tray settings, English and Russian languages, automatic release checks and an optional Windows startup setting.

### Getting started

1. Download `ViewHover-7.0.8-Portable.zip` from Releases and extract the entire archive to a writable folder.
2. Run `ViewHover.exe` and hover over a file in Explorer. Right-click its tray icon to change settings.
3. For video, audio, GIF and PSD previews, run `Setup-Media.cmd` once. This installs the required FFmpeg tools in the application folder. Existing installations with FFmpeg, FFprobe and FFplay on PATH can also be used.
4. To change the language, open Настройки → Общие → English.
5. The optional Explorer preview panel uses `Install-PreviewPane.cmd`. Windows may request administrator permission for component registration.

Hold **Alt** to interact with the preview. Use **Alt + left-drag** to orbit 3D assets.

### Notes

- Supported on Windows 11 x64. Direct3D 11 hardware acceleration is used where available.
- 3D format support is focused on geometry, skeletons and animation. Some proprietary file variations, materials and Blender modifiers may have limited preview support.
- The package contains third-party license notices. Detailed instructions are included in `README-RU.txt` (Russian and English).

ViewHover checks for newer stable releases at startup and offers an update through the tray. File previews work offline.

