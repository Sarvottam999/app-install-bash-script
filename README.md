# Flutter App Install Bash Script

A simple bash script to automate Flutter APK building and installation process with interactive menu options.

## Features

- 📱 Interactive menu-driven interface
- 🔧 Build Flutter APK in release mode
- 📲 Install APK to connected Android devices
- 🔍 Automatic device detection
- ✅ Error handling and status feedback
- 📦 Support for existing APK installation

## Prerequisites

Before using this script, ensure you have the following installed:

- [Flutter SDK](https://flutter.dev/docs/get-started/install)
- [Android SDK](https://developer.android.com/studio) with ADB (Android Debug Bridge)
- USB debugging enabled on your Android device
- Device connected via USB or available over network

## Installation

1. Clone this repository:
```bash
git clone https://github.com/Sarvottam999/app-install-bash-script.git
cd app-install-bash-script
```

2. Make the script executable:
```bash
chmod +x install.sh
```

## Usage

Run the script from your Flutter project root directory:

```bash
./install.sh
```

### Menu Options

When you run the script, you'll see three options:

**1. Create APK only**
- Builds Flutter APK in release mode
- Does not install the APK
- APK will be saved to `build/app/outputs/flutter-apk/app-release.apk`

**2. Create APK and install it**
- Builds Flutter APK in release mode
- Automatically installs the APK to connected device
- Provides success/failure feedback

**3. Install existing APK**
- Installs previously built APK from the standard Flutter build path
- Skips the build process
- Useful for quick reinstalls

## File Structure

```
app-install-bash-script/
├── install.sh          # Main installation script
└── README.md           # This file
```

## Script Details

The script performs the following operations:

- **Device Detection**: Uses `adb devices` to check connected Android devices
- **APK Building**: Executes `flutter build apk --release` for production builds
- **Installation**: Uses `flutter install` or `adb install -r` commands
- **Error Handling**: Checks command exit codes and provides appropriate feedback

## Default APK Path

The script looks for APK files at:
```
build/app/outputs/flutter-apk/app-release.apk
```

## Troubleshooting

### Common Issues

1. **"flutter command not found"**
   - Ensure Flutter SDK is installed and added to PATH
   - Run `flutter doctor` to verify installation

2. **"adb command not found"**
   - Install Android SDK and add platform-tools to PATH
   - Ensure ADB is properly configured

3. **"No devices found"**
   - Enable USB debugging on your Android device
   - Check USB connection or try different cable
   - Run `adb devices` to verify device recognition

4. **"Build failed"**
   - Ensure you're running the script from Flutter project root
   - Check for Flutter project errors with `flutter doctor`
   - Verify all dependencies are properly installed

5. **"Installation failed"**
   - Check if device has sufficient storage space
   - Ensure USB debugging is enabled
   - Try uninstalling previous version manually

## Requirements

- Linux/macOS/Windows with Bash support
- Flutter SDK 2.0+ (recommended)
- Android SDK with ADB
- Android device with USB debugging enabled

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**Sarvottam999**
- GitHub: [@Sarvottam999](https://github.com/Sarvottam999)

## Support

If you encounter any issues or have questions, please [open an issue](https://github.com/Sarvottam999/app-install-bash-script/issues) on GitHub.

---

⭐ If this script helps you, please consider giving it a star on GitHub!
