# I have `build-tools` installed but the extension doesn't see it.

The extension relies on the long-form name for the `build-tools` executable to avoid any unintended behavior. This landed in [electron/build-tools-installer#6](https://github.com/electron/build-tools-installer/pull/6) but hasn't been released yet.

You can use the existing `e` executable by changing the setting under the extension's settings.

[[https://github.com/dsanders11/vscode-electron-build-tools/blob/main/docs/images/executable-setting.png|alt=Electron Build Tools executable setting]]