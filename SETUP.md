# Unstoppable Wallet iOS - Development Setup Guide

## Prerequisites

### Required Software

1. **Xcode** (latest version recommended)
   - Check: `xcodebuild -version`
   - Install from Mac App Store if needed

2. **Swift** (comes with Xcode)
   - Check: `swift --version`
   - Should be Swift 6.2+ for this project

3. **Ruby** (for Fastlane - optional for basic development)
   - Check: `ruby --version`
   - Ruby 3.0+ recommended (see Gemfile)

### System Requirements

- macOS (latest version recommended)
- Xcode Command Line Tools
- Sufficient disk space for dependencies (~2-3 GB)

## Setup Steps

### 1. Clone the Repository

```bash
git clone git@github.com:horizontalsystems/unstoppable-wallet-ios.git
cd unstoppable-wallet-ios
```

### 2. Create Configuration Files

The project requires configuration files for Development and Production builds. Copy the templates:

```bash
cd UnstoppableWallet/UnstoppableWallet/Configuration
cp Development.template.xcconfig Development.xcconfig
cp Production.template.xcconfig Production.xcconfig
```

**Note:** The template files contain placeholder values. For production builds, you'll need to fill in actual API keys. For development, the defaults should work for basic functionality.

### 3. Install Swift Package Dependencies

The project uses **Swift Package Manager (SPM)** for dependencies. Dependencies will be automatically resolved when you open the project in Xcode, but you can also resolve them manually:

```bash
# Open the workspace in Xcode (recommended)
open UnstoppableWallet/UnstoppableWallet.xcworkspace

# OR resolve packages via command line
xcodebuild -resolvePackageDependencies \
  -project UnstoppableWallet/UnstoppableWallet.xcodeproj
```

**Note:** The first time you open the project, Xcode will automatically fetch all Swift Package dependencies. This may take several minutes depending on your internet connection.

### 4. Install Ruby Dependencies (Optional - for Fastlane)

If you plan to use Fastlane for deployment/CI:

```bash
# Install Bundler if not already installed
gem install bundler

# Install dependencies
bundle install
```

## Running the App

### Option 1: Using Xcode (Recommended)

1. **Open the workspace:**
   ```bash
   open UnstoppableWallet/UnstoppableWallet.xcworkspace
   ```
   ⚠️ **Important:** Always open the `.xcworkspace` file, NOT the `.xcodeproj` file.

2. **Select a scheme:**
   - For development: Select **"Development"** scheme
   - For production: Select **"Production"** scheme

3. **Select a simulator:**
   - Choose any iOS Simulator (e.g., iPhone 15 Pro, iOS 17+)

4. **Build and Run:**
   - Press `⌘R` or click the Run button
   - First build may take 5-10 minutes as it compiles all dependencies

### Option 2: Using Command Line

```bash
# Build for Development
xcodebuild -workspace UnstoppableWallet/UnstoppableWallet.xcworkspace \
  -scheme Development \
  -sdk iphonesimulator \
  -destination 'platform=iOS Simulator,name=iPhone 15 Pro' \
  build

# Run in Simulator
xcodebuild -workspace UnstoppableWallet/UnstoppableWallet.xcworkspace \
  -scheme Development \
  -sdk iphonesimulator \
  -destination 'platform=iOS Simulator,name=iPhone 15 Pro' \
  test
```

## Project Structure

- **UnstoppableWallet/UnstoppableWallet/** - Main app source code
- **UnstoppableWallet/Widget/** - iOS Widget extension
- **UnstoppableWallet/IntentExtension/** - Siri Shortcuts extension
- **Configuration/** - Build configuration files (xcconfig)
- **fastlane/** - Fastlane automation scripts

## Dependencies

The project uses **Swift Package Manager** with many dependencies including:

- Blockchain kits: BitcoinKit, EthereumKit, TronKit, TonKit, StellarKit, etc.
- UI libraries: RxSwift, SnapKit, Kingfisher, SkeletonView
- Utilities: KeychainAccess, GRDB, ObjectMapper
- And many more...

All dependencies are managed automatically by Xcode when you open the workspace.

## Troubleshooting

### Build Errors

1. **"No such module" errors:**
   - Clean build folder: `⌘⇧K` in Xcode
   - Resolve packages: File → Packages → Reset Package Caches
   - Rebuild: `⌘B`

2. **Configuration file errors:**
   - Ensure `Development.xcconfig` and `Production.xcconfig` exist
   - Check they're not empty (should have content from templates)

3. **Package resolution failures:**
   - Check internet connection
   - Try: File → Packages → Reset Package Caches
   - Delete `~/Library/Developer/Xcode/DerivedData` if needed

### Simulator Issues

1. **Simulator won't launch:**
   - Reset simulator: Device → Erase All Content and Settings
   - Try a different simulator device

2. **App crashes on launch:**
   - Check console logs in Xcode
   - Verify configuration files are properly set up
   - Some features may require API keys to function properly

## Next Steps

- Review the codebase structure
- Check `CONTRIBUTE.md` for contribution guidelines
- Set up API keys in configuration files if needed for full functionality
- Explore the app in the simulator

## Additional Resources

- [Unstoppable Wallet Website](https://unstoppable.money)
- [GitHub Repository](https://github.com/horizontalsystems/unstoppable-wallet-ios)

