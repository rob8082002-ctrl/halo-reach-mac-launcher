# halo-reach-mac-launcher
Apple Silicon launcher that locally builds Halo: Reach from your own extracted Xbox 360 files.

## Mac setup

1. Download and extract the [v0.1.1 source ZIP](https://github.com/rob8082002-ctrl/halo-reach-mac-launcher/releases/download/v0.1.1/halo-reach-mac-launcher-0.1.1-source.zip).
2. On an Apple Silicon Mac running macOS 14 or later, install the Xcode Command Line Tools and Homebrew. Run `brew install python cmake ninja`.
3. Extract the [ReXGlue 0.10.0 Mac ARM64 SDK](https://github.com/rexglue/rexglue-sdk/releases/tag/v0.10.0) into `sdk/` inside the extracted project. The SDK folder should directly contain `bin/rexglue` and `lib/cmake/rexglue`.
4. From the extracted project folder, run `bash make-launcher.sh`. Open **Halo Reach Launcher.app** and keep it beside the source files.

## Import your Xbox 360 game and DLC

1. Click **Import Folders…** and select your extracted World-English Xbox 360 game folder. The supported revision is title `4D53085B`, media `566C10D3`, XEX `0.0.0.1`.
2. To import your optional Noble, Defiant, and Anniversary DLC, select the folder containing `0000000000000000/4D53085B`. The launcher validates the DLC and copies it into a separate local profile.
3. Click **Build App** to generate code, compile, and sign locally. The first build can take several minutes. Click **Play** when it finishes.

The source ZIP contains the launcher and build files. Supply your own extracted Xbox 360 game and DLC files.

## Credits

OpenAI Codex contributed macOS launcher and build tooling, the public SDK integration, and local verification. The upstream RecompiledHaloReach and ReXGlue contributors retain credit for their work.

## Support

[Support Robert McNiel’s porting work on Venmo](https://www.venmo.com/u/Rob808_2002).
