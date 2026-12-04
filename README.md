# Zapp Desktop

Downloads for Zapp Desktop. Get the installer from [Releases](https://github.com/dimsmaul/desktop/releases/latest):

- macOS Apple silicon: `Zapp_<version>_aarch64.dmg`
- macOS Intel: `Zapp_<version>_x64.dmg`
- Windows: `Zapp_<version>_x64-setup.exe`

Or on macOS with Homebrew:

```sh
brew tap dimsmaul/homebrew https://github.com/dimsmaul/homebrew
brew trust dimsmaul/homebrew
brew install --cask zapp
```

The apps are not code-signed yet, so macOS and Windows warn on first launch.
Releases are published here by the Zapp Desktop release pipeline.
