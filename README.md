# Every Single C++ Compiler Installation Guide

A comprehensive guide to installing every major C++ compiler across different platforms.

## Table of Contents
- [Windows Compilers](#windows-compilers)
- [Linux Compilers](#linux-compilers)
- [macOS Compilers](#macos-compilers)
- [Cross-Platform Compilers](#cross-platform-compilers)
- [Embedded & Specialized Compilers](#embedded--specialized-compilers)
- [Compiler Version Managers](#compiler-version-managers)

---

## Windows Compilers

### Microsoft Visual C++ (MSVC)
**Official Microsoft compiler for Windows**

```powershell
# Option 1: Install Visual Studio 2022 Community
winget install Microsoft.VisualStudio.2022.Community

# Option 2: Install Build Tools only (no IDE)
winget install Microsoft.VisualStudio.2022.BuildTools

# Option 3: Download from https://visualstudio.microsoft.com/
```

### MinGW-w64 (GCC for Windows)
**GCC compiler suite for Windows**

```powershell
# Option 1: Via MSYS2 (recommended)
winget install MSYS2.MSYS2
# Then in MSYS2 terminal:
pacman -S mingw-w64-x86_64-gcc

# Option 2: Standalone from https://www.mingw-w64.org/
```

### Clang/LLVM for Windows
**LLVM-based compiler for Windows**

```powershell
# Via official installer
winget install LLVM.LLVM

# Or download from https://releases.llvm.org/
```

### Intel C++ Compiler (ICX/ICC)
**Intel's optimized compiler**

```powershell
# Download from Intel oneAPI Base Toolkit
# https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit.html
```

### Embarcadero C++ Builder
**RAD Studio compiler**

```
Download from: https://www.embarcadero.com/products/cbuilder
```

### Digital Mars C++
**Fast compiler by Walter Bright**

```
Download from: https://digitalmars.com/download/freecompiler.html
```

### Tiny C Compiler (TCC) - Windows Build
**Lightweight C compiler with C++ support**

```
Download from: https://bellard.org/tcc/ or https://github.com/TinyCC/tinycc
```

---

## Linux Compilers

### GCC (GNU Compiler Collection)
**The standard Linux compiler**

```bash
# Debian/Ubuntu
sudo apt update
sudo apt install build-essential

# Fedora/RHEL/CentOS
sudo dnf install gcc gcc-c++

# Arch Linux
sudo pacman -S gcc

# OpenSUSE
sudo zypper install gcc gcc-c++

# Alpine
sudo apk add build-base
```

### Clang/LLVM
**Modern C++ compiler with excellent diagnostics**

```bash
# Debian/Ubuntu
sudo apt install clang llvm

# Fedora
sudo dnf install clang llvm

# Arch Linux
sudo pacman -S clang llvm

# Install specific version (Ubuntu example)
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 18  # for version 18
```

### Intel C++ Compiler (ICX/ICC)
**Intel's optimized compiler for Linux**

```bash
# Install Intel oneAPI
wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
sudo apt-key add GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
echo "deb https://apt.repos.intel.com/oneapi all main" | sudo tee /etc/apt/sources.list.d/oneAPI.list
sudo apt update
sudo apt install intel-oneapi-compiler-dpcpp-cpp-and-cpp-classic
```

### NVIDIA HPC C++ Compiler (formerly PGI)
**Optimized for NVIDIA GPUs**

```bash
# Download from NVIDIA HPC SDK
# https://developer.nvidia.com/hpc-sdk
wget https://developer.download.nvidia.com/hpc-sdk/...
```

### AMD Optimizing C++ Compiler (AOCC)
**AMD's optimized compiler**

```bash
# Download from AMD Developer Central
# https://developer.amd.com/amd-aocc/
```

### Oracle Developer Studio
**Oracle's C++ compiler for Linux**

```bash
# Download from Oracle website
# https://www.oracle.com/tools/developerstudio/
```

### Tiny C Compiler (TCC)
**Extremely fast lightweight compiler**

```bash
# Debian/Ubuntu
sudo apt install tcc

# Arch Linux
sudo pacman -S tcc

# From source
git clone https://repo.or.cz/tinycc.git
cd tinycc
./configure
make
sudo make install
```

### IBM XL C/C++
**IBM's optimized compiler for Power and z/Architecture**

```bash
# Available for IBM Power and System z
# Contact IBM or check https://www.ibm.com/products/xl-cpp-linux-compiler
```

---

## macOS Compilers

### Apple Clang (Xcode Command Line Tools)
**Default compiler for macOS**

```bash
# Install Xcode Command Line Tools
xcode-select --install

# Or install full Xcode from App Store
# https://apps.apple.com/app/xcode/id497799835
```

### GCC via Homebrew
**GNU compiler on macOS**

```bash
# Install Homebrew first: https://brew.sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install GCC
brew install gcc

# Use specific version
brew install gcc@13
```

### LLVM via Homebrew
**Full LLVM toolchain**

```bash
brew install llvm

# Add to PATH (add to ~/.zshrc or ~/.bash_profile)
export PATH="/usr/local/opt/llvm/bin:$PATH"
```

### Intel C++ Compiler for macOS
**Intel's optimized compiler**

```bash
# Download Intel oneAPI Base Toolkit for macOS
# https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit.html
```

---

## Cross-Platform Compilers

### Emscripten
**Compile C++ to WebAssembly**

```bash
# Linux/macOS
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install latest
./emsdk activate latest
source ./emsdk_env.sh

# Windows
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
emsdk install latest
emsdk activate latest
emsdk_env.bat
```

### Zig C++ Compiler
**Zig can compile C++**

```bash
# Linux
wget https://ziglang.org/download/...
# Or use package manager

# macOS
brew install zig

# Windows
winget install zig.zig

# Use as C++ compiler
zig c++ -o program program.cpp
```

### CircleC++ Compiler
**Next-generation C++ compiler**

```bash
# Download from https://www.circle-lang.org/
```

---

## Embedded & Specialized Compilers

### ARM Compiler (Arm Compiler for Embedded)
**Official ARM compiler**

```bash
# Download from ARM Developer
# https://developer.arm.com/tools-and-software/embedded/arm-compiler
```

### GCC ARM Embedded
**GCC for ARM Cortex-M and Cortex-R**

```bash
# Ubuntu/Debian
sudo apt install gcc-arm-none-eabi

# Windows
winget install Arm.GnuArmEmbeddedToolchain

# macOS
brew install gcc-arm-embedded
```

### AVR-GCC
**GCC for AVR microcontrollers (Arduino)**

```bash
# Ubuntu/Debian
sudo apt install gcc-avr avr-libc

# macOS
brew install avr-gcc

# Windows - included with Arduino IDE
```

### SDCC (Small Device C Compiler)
**Compiler for 8-bit microcontrollers**

```bash
# Ubuntu/Debian
sudo apt install sdcc

# macOS
brew install sdcc

# Windows - download from http://sdcc.sourceforge.net/
```

### Green Hills Compiler
**Commercial compiler for embedded systems**

```
Purchase and download from: https://www.ghs.com/
```

### IAR Embedded Workbench
**Professional embedded compiler**

```
Purchase and download from: https://www.iar.com/
```

### Keil MDK (ARM)
**ARM development toolchain**

```
Download from: https://www.keil.com/
```

### Texas Instruments C/C++ Compiler
**For TI microcontrollers**

```
Download Code Composer Studio from: https://www.ti.com/tool/CCSTUDIO
```

### Microchip XC Compilers
**For PIC and AVR microcontrollers**

```
Download from: https://www.microchip.com/en-us/tools-resources/develop/microchip-studio
```

---

## Compiler Version Managers

### GCC/Clang Version Management on Linux

#### update-alternatives (Debian/Ubuntu)
```bash
# Configure multiple GCC versions
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 110
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 130
sudo update-alternatives --config gcc

# Same for g++
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 110
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 130
sudo update-alternatives --config g++
```

#### Environment Modules
```bash
# Install environment modules
sudo apt install environment-modules

# Load specific compiler version
module load gcc/13.2.0
```

### Compiler Explorer (Online)
**Try compilers in your browser**
```
Visit: https://godbolt.org/
Supports 50+ compilers including GCC, Clang, MSVC, ICC, and many more
```

---

## Verification

After installing any compiler, verify the installation:

```bash
# GCC
gcc --version
g++ --version

# Clang
clang --version
clang++ --version

# MSVC (Windows, from Developer Command Prompt)
cl

# Intel
icx --version    # Linux/macOS
icl              # Windows

# Check compiler location
which g++        # Linux/macOS
where g++        # Windows
```

---

## Quick Comparison

| Compiler | Platforms | Best For | License |
|----------|-----------|----------|---------|
| GCC | Linux, macOS, Windows | General purpose, open source | GPL |
| Clang | All | Modern C++, diagnostics | Apache 2.0 |
| MSVC | Windows | Windows development, Visual Studio | Proprietary |
| Intel ICC/ICX | All | Performance optimization | Proprietary (free version available) |
| Emscripten | All → WebAssembly | Web applications | MIT |
| ARM Compiler | ARM targets | ARM embedded systems | Proprietary |
| TCC | Linux, Windows | Fast compilation, scripting | LGPL |

---

## Testing Your Compiler

Create a simple test file `hello.cpp`:

```cpp
#include <iostream>

int main() {
    std::cout << "Hello from C++!" << std::endl;
    
    #ifdef __GNUC__
    std::cout << "GCC " << __GNUC__ << "." << __GNUC_MINOR__ << std::endl;
    #endif
    
    #ifdef __clang__
    std::cout << "Clang " << __clang_major__ << "." << __clang_minor__ << std::endl;
    #endif
    
    #ifdef _MSC_VER
    std::cout << "MSVC " << _MSC_VER << std::endl;
    #endif
    
    return 0;
}
```

Compile and run:
```bash
# GCC/Clang/MinGW
g++ -std=c++20 hello.cpp -o hello
./hello

# MSVC
cl /EHsc /std:c++20 hello.cpp
hello.exe

# Emscripten
em++ hello.cpp -o hello.html
```

---

## Additional Resources

- **Compiler Explorer**: https://godbolt.org/
- **C++ Standard**: https://isocpp.org/
- **GCC Documentation**: https://gcc.gnu.org/
- **Clang Documentation**: https://clang.llvm.org/
- **MSVC Documentation**: https://docs.microsoft.com/en-us/cpp/
- **CMake** (build system): https://cmake.org/

---

## Contributing

Found a compiler not listed here? Please submit a pull request or open an issue!

## License

This guide is released under the Creative Commons CC0 1.0 Universal license (Public Domain).
