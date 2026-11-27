# Mac code tools

Install the coding CLIs, editors, and terminal apps selected from my Apple Silicon Mac. Paste this command into Terminal on a new Mac:

```sh
setup=$(mktemp) && /usr/bin/curl -fsSL https://raw.githubusercontent.com/ejlu/mac-code-tools/main/install -o "$setup" && /bin/bash "$setup"
```

Append any combination of `--docker`, `--android-studio`, and `--xcode` to that command to include those apps alongside the base tools. If you already cloned the repo, run `./install` directly. To include all three from a checkout, run:

```sh
./install --docker --android-studio --xcode
```

Docker Desktop and Android Studio install through Homebrew. Full Xcode comes from the Mac App Store via `mas`. Sign in to the App Store first if you select Xcode. Open each newly installed app to complete its first-run setup. [Mac App Store CLI](https://github.com/mas-cli/mas)

Add `--dry-run` to any command to preview it. The installer checks for each CLI on PATH and for apps in the system and user Applications folders. You can rerun it after an interruption.

On a fresh Mac, use an administrator account and keep Terminal open for Homebrew and Apple Command Line Tools prompts. Homebrew installs its current packages. Kimi uses the original `kimi-cli` Python package through uv, and DeepSeek Harness uses the npm CLI version found on the source Mac. [Homebrew installation guide](https://docs.brew.sh/Installation)

If your next Terminal session cannot find a tool, add these lines to `~/.zprofile` and reopen Terminal:

```sh
eval "$(/opt/homebrew/bin/brew shellenv)"
export PATH="$HOME/.local/bin:$PATH"
```

Open the tools you use and sign in.
