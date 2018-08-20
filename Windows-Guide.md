# How to make smart cube timer works on Windows

**Do at your own risk.**

1. Make sure you turned on Bluetooth
1. Download and install [Chrome Dev](https://www.google.com/chrome/dev/)
1. Launch Chrome Dev, and navigate to [chrome://flags/#enable-experimental-web-platform-features](chrome://flags/#enable-experimental-web-platform-features)
1. Toggle "Experimental Web Platform features" dropdown to "Enabled"
1. Close Chrome Dev
1. Open command prompt or powershell
1. Launch Chrome Dev with `--enable-features=NewBLEWinImplementation` flag enabled. For example, type `"C:\Program Files (x86)\Google\Chrome Dev\Application\chrome.exe" --enable-features=NewBLEWinImplementation`
1. Now you can use smart cube timer