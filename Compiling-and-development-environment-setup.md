It is often very confusing with multiple compilers when working with embedded systems. Hence, it would be very good to write few words on the compilation environment, creating very clear instructions how to compile the ***board-native*** binaries with ***arm-gcc*** cross compiler and how to compile the ***emulator***  with ***i386-gcc*** native compiler.

The desktop and embedded software development setup environment for ***Linux (32 & 64 bit)*** is discussed in the sections below.

* Pre-requisites and software dependencies
* Path setup
* Git cloning
* Desktop software compiling and development 
* Embedded software compiling and development 

### Pre-requisites and software dependencies
Compiling the ***emulator*** binaries with the ***i386-gcc*** native compiler may need the following packages:

- build-essential
- gcc-multilib
- gcc-4.8-multilib
- g++-multilib
- g++-4.8-multilib
- ia32-libs 
- ia32-libs-multiarch
- libc6-dev
- libgmp-dev
- libmpfr-dev
- libmpc-dev 

These can be installed either using GUI ***Synaptic Package Manager*** or ***Command Line Interface (CLI)***. The ***CLI*** uses ***apt-get install*** under ***Linux***. The ***apt-get install*** can be used in terminal/bash login session as: ***sudo apt-get install package-name***.

```
sudo apt-get install build-essential gcc-multilib gcc-4.8-multilib 
g++-multilib g++-4.8-multilib ia32-libs ia32-libs-multiarch 
libc6-dev libgmp-dev libmpfr-dev libmpc-dev 
```
Compiling the ***board-native*** binaries with the ***arm-gcc*** cross compiler may need the following packages:

- gcc-arm-4.8.x
- stm32flash

The already compiled and binaries for these can be downloaded from [gcc-arm-4.8.x][1] and [stm32flash][2].

### Path setup
When you install packages either with ***Synaptic Package Manager*** or ***CLI***, the path is added to the ***PATH*** environment variable by default. However, for manual installations or already built and downloaded packages, the path should be added to the **PATH** environment variable explicitly using ***export PATH=*** as follows:

```
export PATH=${PATH}:/absolute/path/to/gcc-arm-4.8.x/bin/
export PATH=${PATH}:/absolute/path/to/stm32flash/
```
To add these to the ***PATH*** environment variable persistently on each login session in terminal/bash login session, please add the above lines to ~/.bashrc file and save it.

### Git cloning
You should have ***git*** account and also ***SSH*** configured for your ***git*** in your local machine. For configuring the ***git*** URL over ***ssh***, please refer to [SSH configuration][3].

```
cd ~
mkdir Ell-i
cd Ell-i
git clone git@github.com:Ell-i/Runtime.git
```
**Useful links**
- Rebasing -> [Git best practices][5]
- Pull requests -> [Using pull requests][6]
- Git configuration -> [First time git setup][7]
- Git push configuration -> [Push.default matching or simple][8]

### Desktop software compiling and development
To build and compile ***emulator***, open the terminal/bash login session and go to the ***build*** folder in ***Runtime***

```
cd Runtime/stm32/build
```
Then execute:

```
make sketch.cpp
make PLATFORM=emulator
```
To build test cases, go to ***tests*** folder

```
cd Runtime/stm32/tests
make PLATFORM=emulator
```
Now, the ***emulator*** is built and the ***libemulator.so*** dynamic shared library can be used in [Robot Framework Test Scripts][4] using 32-bit ***Python*** *ctypes* module. The binaries and shared library can be found in ***Runtime/build*** folder.

***Note 03-06-2014 Tuesday***

The changes to the ***Runtime/stm32/make/app.mk*** and ***Runtime/stm32/make/emulator.mk*** files for compiling and building shared dynamic library for ***Emulator*** have not been committed to the Runtime main branch. It will be soon committed and pushed in near future. 

### Embedded software compiling and development
To build and compile ***sketch.cpp*** which may contain code for ***native-board*** i.e. header file stm32f0xx.h for ***stm32f0xx*** , arduino header files for ***Arduino*** API and C code for accessing the ***peripherals*** and ***registers***, open the terminal/bash login session and go to the ***build*** folder in ***Runtime***

```
cd Runtime/stm32/build
```
Then execute:

```
make sketch.cpp
make PLATFORM=arduino
```
This will create sketch.hex file in the ***Runtime/build/*** folder. The ***.hex*** file can be uploaded to the ***native-board*** using the ***stm32flash*** software. For uploading the ***.hex*** file to the ***native-board***, please connect the device to Linux machine via ***USB*** and open the terminal/bash login session. Then execute:

```
sudo chmod 666 /dev/ttyUSB0
stm32flash -w sketch.hex -v -g 0 /dev/ttyUSB0
```
This will upload the ***.hex*** file to the ***native-board***.

[1]: https://launchpad.net/gcc-arm-embedded/+download
[2]: https://github.com/Ell-i/stm32flash
[3]: https://help.github.com/articles/generating-ssh-keys
[4]: https://github.com/Ell-i/ELL-i-PyBot-Tests/tree/master/test-scripts
[5]: http://www.freelists.org/post/ell-i-developers/Git-best-practises-2-Rebasing-your-changes-on-the-elli-master
[6]: https://help.github.com/articles/using-pull-requests
[7]: http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup
[8]: http://stackoverflow.com/questions/13148066/warning-push-default-is-unset-its-implicit-value-is-changing-in-git-2-0