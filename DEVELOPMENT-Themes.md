# Clash Verge Themes for Windows

Based on upstream v2.6.0, commit a5f58a7f5a95eb59cba5e6b7bbe3bb858185c8fd.
Project: D:\aproject\ClashMetaForWindows
Repository: https://github.com/Wodecj/ClashMetaForWindows

## Use

Open Settings → Theme (the custom-theme editor), choose a background image,
select its fit and overlay level, then Save. PNG, JPG, WebP and BMP images up to
5 MiB are supported. The preview shows the selected original image.

Contain is the default: no cropping or distortion, with margins when aspect
ratios differ. Cover preserves proportions and crops edges. Stretch fills the
window and may distort the picture. Overlay 0% shows the image clearly; 100%
hides it. Remove image restores the regular theme after saving. Cancel discards
unsaved image and appearance changes. Text contrast shadows are not added.

Images are stored inside local configuration, independent of the original file.
Settings survive restart. Backups of configuration can include the image.

## Environment and build

Windows 10/11, Visual Studio 2022 Build Tools (Desktop development with C++,
Windows SDK and ARM64 MSVC tools for cross compilation), WebView2 Runtime,
Node.js 26.15.0, pnpm 12.29.0, Rust 1.100.1. Versions follow upstream v2.6.0.

```powershell
git clone https://github.com/Wodecj/ClashMetaForWindows.git D:\aproject\ClashMetaForWindows
cd D:\aproject\ClashMetaForWindows
npm install -g pnpm@12.29.0
rustup toolchain install 1.100.1
rustup default 1.100.1
rustup target add aarch64-pc-windows-msvc x86_64-pc-windows-msvc
pnpm install --frozen-lockfile
pnpm typecheck
pnpm run prebuild aarch64-pc-windows-msvc
node node_modules/@tauri-apps/cli/tauri.js build --target aarch64-pc-windows-msvc --bundles nsis -- --locked
```

For x64 use x86_64-pc-windows-msvc in both prebuild and build commands. Output:
target/<target>/release/bundle/nsis/*-setup.exe. For development run
`pnpm run prebuild x86_64-pc-windows-msvc` then `pnpm dev:tauri`.

## Packaging and publishing

From 2.5.8-themes.2, the Windows Themes Actions workflow builds Windows x64 only, checks
TypeScript and changed frontend files, then uploads installers, source archive,
license, notices, source commit, third-party version record and SHA-256 sums.
A separate job signs the installer for the Tauri updater and verifies the
signature against the app's public key. A main branch build does not publish.
After a successful build, push a matching new tag such as v2.6.0-themes.1
on that same commit. The tag workflow rebuilds and verifies the artifacts
before publishing the installer, signature, latest.json, source and notices.

Automatic update checks are off by default. Use Settings to check manually.
The updater reads only the Themes release manifest. Its signature is separate
from Windows Authenticode. The installer has no Authenticode certificate.

The application name is Clash Verge Themes and its data directory is
%APPDATA%\io.github.wodecj.clash-verge-themes. Official configuration is not
automatically imported. The underlying upstream service is shared: exit the
other Clash Verge instance before running this fork.

## Main changes

Frontend: theme-viewer.tsx, use-custom-theme.ts, utils/wallpaper.ts.
Backend: IVergeTheme persists background_image, background_fit and
background_opacity. Configuration mutations use the existing shared intent and
patch/persistence path. Image selection uses the WebView's file picker.

The original upstream workflows are retained in .github/upstream-workflows
as reference, rather than running upstream release and notification jobs in
this independent repository. GPL-3.0-only applies; see LICENSE and NOTICE-Themes.md.

Version 2.5.8-themes.2 fixes all normal, hovered and selected proxy cards, subscription
and extension cards, and page input surfaces to follow the wallpaper overlay.
At 0% their backgrounds are transparent; selection borders remain visible.
The published installer is x64 only. ARM64 commands above are for reference.
