## System Requirements
Composer requires PHP 5.3.2+ to run. A few sensitive php settings and compile flags are also required, but when using the installer you will be warned about any incompatibilities.

## Download and Install Visual C++
In order to run PHP on Windows 10, you will need to install Visual C++ Redistributable.

## Download and Extract PHP or XAMPP server
requirement:
Before start installation, Open php.ini file, you can find this file in the "C:\xampp\php" path.

Make sure these lines are enable by removing the semicolon (;) from the start.
```
extension=php_openssl.dll
extension=php_curl.dll
```
Restart your xampp, extension should be enabled after that. Now we are ready to install Composer set up ( go to next step ).

## Installation - Windows
### Using the Installer
This is the easiest way to get Composer set up on your machine.

Download and run Composer-Setup.exe. It will install the latest Composer version and set up your PATH so that you can call composer from any directory in your command line.

Note: Close your current terminal. Test usage with a new terminal: This is important since the PATH only gets loaded when the terminal starts.

## Set Path
Now set path, So we can access composer from cmd.
* Right Click My Computer or This PC shortcut.
* Click Properties.
* You should see a section of control Panel - Control Panel\System and Security\System.
* Click **Advanced System Settings** on the Left menu.
* Click **Environment Variables** towards the bottom of the window.
* Select PATH in the user variables and system variables list.
* Append your Path example (C:\Users\<your user name>\AppData\Roaming\Composer) to your PATH variable, separated from the already existing string by a semi colon.
```
C:\Users\<UserName>\AppData\Roaming\Composer
C:\Users\<username>\AppData\Local\Composer
C:\ProgramData\ComposerSetup\bin\
```
* Click OK
* Restart your machine. Or, restart explorer.

## Test Composer
* Open up Command Prompt and type **composer -V** (that’s uppercase V).
* If all was installed correctly, you should see a version number.