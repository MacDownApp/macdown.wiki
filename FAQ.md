## Building MacDown

### Xcode shows error `Dependency/peg-markdown-highlight/greg.c:3:10: 'stdio.h' file not found`.

You need to install “command-line tools” to build dependencies. If you’re on OS X 10.9 (Mavericks) or later, install them with the following command:

    xcode-select --install

If you’re on 10.8 (Mountain Lion), you may need to install command-line tools from Xcode’s Preferences, or from the installer downloaded from Apple.

Read [this technical note](https://developer.apple.com/library/ios/technotes/tn2339/_index.html#//apple_ref/doc/uid/DTS40014588-CH1-DOWNLOADING_COMMAND_LINE_TOOLS_IS_NOT_AVAILABLE_IN_XCODE_FOR_OS_X_10_9__HOW_CAN_I_INSTALL_THEM_ON_MY_MACHINE_) from Apple for more detailed instructions.

### Xcode shows error `Command /Applications/.../yacc failed with exit code 1`

This is caused by a bug in CocoaPods 0.35. You need to install an older version of CocoaPods, and use it instead:

    gem install cocoapods -v 0.34.4   # Install an older version.
    pod _0.34.4_ install              # Use the older version.

See [this issue](../issues/220) for detailed explanations. If you find this annoying, click [this link](CocoaPods/CocoaPods/issues/2259) and complain. They might need some extra push to fix this as soon as possible.

### I can’t run `xcode-select` in the terminal.

This is possible if you’re on an old version os OS X. Read [this entry](#user-content-xcode-shows-error-dependencypeg-markdown-highlightgregc310-stdioh-file-not-found).