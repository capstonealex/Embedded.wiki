## Using cross-toolchain repository install armhf package
   ```apt-cache search cross-build-essential
      sudo apt install crossbuild-essential-armhf
   ``` 
## Test Installation 
* Test installation by calling it directly: `arm-linux-gnueabihf-g++ -v`
* Return should be: ```“COLLECT_GCC=arm-linux-gnueabihf-g++ …
Thread model: posix
gcc version 6.3.0 20170516 (Debian 6.3.0-18) ”```

## Emulate armhf architecture with QEMU
* `sudo apt install qemu-user-static`
* Notify dpkg (package management system) that multiple architecture packages will be on the machine.
```linux
user@desktop:~$ sudo dpkg --add-architecture armhf
user@desktop:~$ dpkg --print-foreign-architectures
armhf ”
```
* Check for success with: `user@desktop:~$ sudo apt update`
* Return should have several packages ending in `armhf Packages` if not try again.

## Test toolchain compiles and runs under emulator.
* `nano testcross.cpp`
```cpp
#include <iostream>
using namespace std;

int main() 
{
    cout << "Hello, From amrhf architecture!";
    return 0;
}
```
* Save the file to the desktop
* Attempt to compile with -static to statically build the executable.
```linux
user@desktop:~$ arm-linux-gnuabihf-g++ -static testcross.cpp -o testcross
user@desktop:~$ ./testcross
```
* Return should print:`Hello, From amrhf architecture!`

## Set up Multiarch cross-compliation with third-party libraries
*
