# Manual Installation

The recommended way is the interactive installer _\ObjAsm\Build\Tools\OA\_INST.cmd_. It checks that Visual Studio and the Windows SDK are installed, downloads UASM, sets the environment variables, registers DebugCenter and offers to compile the libraries, objects and projects. The detailed manual steps are described in _\ObjAsm\Help\Manual Setup Instructions.txt_. In short:

1. Install Visual Studio 2017 or later (the Community edition is sufficient) with the workload "Desktop development with C++". It provides link.exe and lib.exe.
2. Install the Windows SDK from [https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) to get rc.exe, midl.exe and other build tools.
3. Optional, for UEFI development: get the EFI Toolkit 2.0, which provides fwimage.exe.
4. Get the ObjAsm package from [http://objasm.x10host.com](http://objasm.x10host.com) and install it.
5. Get UASM32.exe and UASM64.exe by running _\ObjAsm\Build\Tools\Assembler\Download\_UASM.cmd_, or download them from [http://www.terraspace.co.uk/uasm.html](http://www.terraspace.co.uk/uasm.html) into the _\ObjAsm\Build\Tools\Assembler_ folder.
6. Set the environment variable OBJASM\_PATH to the installation root, i.e. C:\ObjAsm. Optionally set OBJASM\_VS\_PATH to select a specific Visual Studio installation and EFI\_TOOLKIT\_PATH for UEFI development. MSVS\_PATH and WINKIT\_PATH are no longer required.
7. No paths need to be edited in _\ObjAsm\Build\OA\_SET.cmd_. It detects Visual Studio, the MSVC toolset and the Windows SDK at runtime.
8. Register DebugCenter by running _\ObjAsm\Projects\X\DebugCenter\DebugCenter.exe_ once.
9. Optionally compile the ObjMem library using _\ObjAsm\Code\ObjMem\MakeObjMem3264.cmd_.
10. Optionally compile the objects using _\ObjAsm\Code\Objects\Build\MakeObjects3264AW.cmd_.
11. Optionally compile the examples and projects using _\ObjAsm\Examples\MakeAll.cmd_ and _\ObjAsm\Projects\MakeAll.cmd_.

{% hint style="info" %}
* Some applications may have hard coded paths. Adjust them before compiling
* Some .inc files cannot be used as they are. In most cases, only the API-Name-Prefix must be changed.
{% endhint %}

