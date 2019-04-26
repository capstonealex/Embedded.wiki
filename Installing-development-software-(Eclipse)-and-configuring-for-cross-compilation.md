## Installing Eclipse in Guest OS (in VM)
1. On the guest OS (in VM): Install a web browser such as chrome if there isn't one installed.
```
$ sudo apt update
$ sudo apt install -y chromium-browser
$ chromium-browser #to launch browser
```
2. [Download Eclipse](https://www.eclipse.org/downloads/). This should download a `tar.gz` file that can be extracted in Debian by just double clicking the file. It can also be extracted via command line: `tar -xvzf ecp.tar.gz`
3. Run the `eclipse-inst` executable in the extracted folder.
3. Select the required options in the GUI and follow instructions to install eclipse.

To launch Eclipse:`./eclipse &` 
* Note: you must be in the eclipse directory (cd /ECLIPSE_PATH) before running the launch command.

You can also make a shortcut to launch eclipse by creating a file named `eclipse.desktop`. Open this file with a text editor and add the following:
```
[Desktop Entry]
Name=Eclipse
Type=Application
Exec=/home/debian/eclipse/cpp-2018-12/eclipse/eclipse
Terminal=false
Icon=/home/debian/eclipse/cpp-2018-12/eclipse/icon.xpm
Comment=Integrated Development Environment
NoDisplay=false
Categories=Development;IDE;
Name[en]=Eclipse
Name[en_US]=Eclipse
```
* Note: Change the Exec path and Icon path based on your installation. 

## Setting up cross-compilation in eclipse
4. Chapter 7: Cross-Compilation using Eclipse

## Configure Eclipse for Remote access (RSE)
1. Install RSE on eclipse
* `Help -> Install New Software`
* Select work with: `All Available Sites`
* Search for remote system
* Select Remote System Explorer User Actions and step through install and restart eclipse.
2. Open a remote system explorer tab: `Window>show_view> Other` Select Remote and RSE.
* The tab should be open within eclipse
3. Repeat but install the other available Remote System Explorer install.
4. Set up a new connection with the bellow settings.
* Select Linux
* Host name: 192.168.7.2 and Connection name: BBB
*Files: ssh.files
* Processes: processes.shell.linux
* Shells: ssh.shells
* Make user to `root` and add the default password to `temppwd`
* You should now be able to opent the BBB file system.
5. Copy and paste a file from host to the BBB directory
* Copy the compiled files binaries from the project tab
* Paste it directly into the BBB home directory
* Launch a terminal on the BBB in eclipse by right clicking ssh Shells
* make the file executable: `chmod a+x _nameofile_` to set executable flag our application

##Allow direct executable copying onto BBB with 1 click via scp.
1.


## Set up remote debugging.
1.
