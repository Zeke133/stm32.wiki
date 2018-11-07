Idea was to use only free and open-source tools for development.
Such way it will became cross-platform and let more people to use it.
Also a project is not hard linked to any IDE, so you are free to choose any tools.

Here I will describe development tools stack used me:

1. *Code editor* - **Visual Studio Code**
2. *Console* - **MS PowerShell**
3. *Build generation* - **CMake**
4. *Build automation* - **Make**
5. *Compiler* - **GCC (arm-none-eabi tool-chain)**
6. *Debug and firmware uploading* - **OpenOCD + STLink clone**
7. *Target MCU* - **Board with STM32F103C8T6**

Now step by step about each component:

1. VS Code from my point of view is very user friendly editor with wide abilities for setup your custom development tools.
But any other editor you like can be also used. In `.vscode` directory are ready settings files used.
You need just install and open project folder.
2. I've used Windows 10 PowerShell and MacOS terminals for tools execution.
In case of VSCode - internal terminal you like can be configured.
3. CMake is modern but sometimes not friendly and intuitive tool. Nevertheless there are no alternatives today and it is more useful than raw Make files. `CMakeLists.txt` already configured for your pleasure.
Install CMake, and add CMake to `Path` if it wasn't done automatically. Now you can run scripts from `scripts` folder.
For example `generateBuildTest.bat` to generate Make files and build project first time.
4. Make
5. GCC compiler is used because of alternatives lack. Rust and Clang have no linker for STM32. I've installed it with **arm-none-eabi** toolchain, but it also can be compiled from source like I did on PowerPC Mac because of distributive lack. Don't forget about adding GCC to `Path`.
6. OpenOCD 