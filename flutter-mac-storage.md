# 🛠️ macOS Storage Optimization for Flutter Developers

> A professional guide to reclaiming 60GB+ of storage by automating the cleanup of development caches and SDK artifacts.

## 🚀 The "Two-Step" Automation

Mobile development creates massive amounts of "System Data" (Xcode caches, Gradle artifacts, and Pub dependencies). Use this 2-step process to automate the cleanup of your SSD.

### 1. Installation (Run Once)

This adds a custom `clean-mac` shortcut to your Zsh configuration so you never have to remember these paths again.

```bash
echo "alias clean-mac='rm -rf ~/Library/Developer/Xcode/DerivedData/* && rm -rf ~/.gradle/caches/* && rm -rf ~/.gradle/wrapper/dists/* && rm -rf ~/Library/Caches/* && xcrun simctl delete unavailable && flutter pub cache clean'" >> ~/.zshrc && source ~/.zshrc
```

### 2. Execution
Whenever your Mac feels heavy or storage is low, simply run:

```bash
clean-mac
```

## 🛡️ Is It Safe? (What Happens Next)
Yes, it is 100% safe. This command only deletes temporary cache files, generated build data, and unused simulator runtimes. It does not touch your source code, databases, or personal files.

What to expect after running it:

Longer First Build: Your very first iOS or Android build after running this command will take longer than usual. Xcode and Gradle need to rebuild their indexes and re-download required project dependencies.

Internet Required: Make sure you are connected to the internet the next time you build your project, as flutter pub get and Gradle will need to fetch missing packages.
