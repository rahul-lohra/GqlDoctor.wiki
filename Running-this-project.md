
1. Install Flutter
2. Enable desktop version for your platform - Win/Linux/Mac/Chrome
3. Get the project and run it
4. Common Issues while running project

# Install Flutter
Follow official instruction to install flutter [https://flutter.dev/docs/get-started/install](https://flutter.dev/docs/get-started/install)

Once installed try running `flutter doctor`. It will tell whether all requirements are met are not

# Enable desktop version

Flutter desktop support is not stable yet. So we have to do minor modifications to run flutter desktop apps. Here is official way: [https://flutter.dev/desktop](https://flutter.dev/desktop)
1. Change to flutter master branch -  `flutter channel master`
2. Update flutter repository - `flutter upgrade`
3. To enable platform support 

For Win   - `flutter config --enable-windows-desktop`

For Mac   - `flutter config --enable-macos-desktop`

For Linux - `flutter config --enable-linux-desktop`

To verify if desktop version is enabled or not. Try running `flutter devices`. It will list down connected supported devices

# Get the project & run it
Just do `git clone https://github.com/rahul-lohra/GqlDoctor.git`

Open terminal navigate inside the project folder do the following
1. Get all project dependencies - `flutter pub get`
2. Update project's dependencies - `flutter pub upgrade`
3. If any issues appear, try searching it - most probably it should be found, else look at common problems at the bottom
4. Run the app - 

Linux - `flutter run -d linux`

Mac - `flutter run -d macos`

Win - `flutter run -d windows`

5. That's it

# Common problems while building the project
### Mac issues
1. **Pods is not installed**
- Ensure xcode is installed, if not then please install it
- `sudo gem uninstall cocoapods`
- `sudo gem install cocoapods -v 1.7.5` - Flutter runs smoothly on this version, I don't know why and I have not trued with other version
- `pod setup`

2. **Xcode error** - 

 xcode-select: error: tool ‘xcodebuild’ requires Xcode, but active developer directory ‘/Library/Developer/CommandLineTools’ is a command line tools instance
or

xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at: /Library/Developer/CommandLineTools/usr/bin/xcrun

or 

xcode-select: error: command line tools are already installed, use “Software Update” to install updates

- `xcode-select — install`
- `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`
- `sudo xcodebuild -license accept`

### Windows issues
1. Run flutter doctor
- It might tell you install latest version Visual Studio and you should install it
- It also asks for some specific version of some library
- For missing Windows library follow this answer - [https://stackoverflow.com/a/50606326/5555797](https://stackoverflow.com/a/50606326/5555797)

If still facing issues, head over to [https://github.com/google/flutter-desktop-embedding/issues](https://github.com/google/flutter-desktop-embedding/issues) 







