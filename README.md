This is a fork of LiveCloudKd, which was early developed by Matt Suiche [(www.msuiche.com)](https://www.msuiche.com): https://github.com/msuiche/LiveCloudKd.

## LiveCloudKd (2026)

LiveCloudKd is a tool, that allows you to connect to a Hyper-V guest VM with kd.exe and WinDBG (classic) or WinDBG using EXDI plugin. 

You can use LiveCloudKd EXDI plugin for attaching to Hyper-V VM with kd.exe and WinDBG (classic).  

The tool uses Hyper-V Memory Manager plugin for operations with Hyper-V memory.
The tool has additional options in comparison with LiveKd from Microsoft Sysinternals Suite:

1. Write capabilities (you can write to Hyper-V VM or local OS virtual and physical address space using native WinDBG commands or hvlib API)
2. More performance
3. Support Hyper-V VM with nested virtualization option enabled on Intel-based CPU
4. Support multilingual Windows  

LiveCloudKd. [Download](https://github.com/gerhart01/LiveCloudKd/releases/download/v3.0.0.20260219/LiveCloudKd.v3.0.0.20260219-release.zip)  
Contains EXDI plugin for static dump view:    

![WinDBG (classic)](images/image01.png)  
![WinDBG](images/image02.png)  

LiveCloudKd is based on the hvlib.dll library (Hyper-V Memory Manager plugin). Other tools, that were developed using this library:

LiveCloudKd EXDI live debugger.               [Download](https://github.com/gerhart01/LiveCloudKd/releases/download/v1.0.20251103/LiveCloudKd.EXDI.debugger.v1.0.20251103.zip). [Readme](https://github.com/gerhart01/LiveCloudKd/blob/master/ExdiKdSample/LiveDebugging.md)  
Hyper-V Virtual Machine plugin for MemProcFS. [Download](https://github.com/gerhart01/LiveCloudKd/releases/download/v1.5.20260219/leechcore_hyperv_plugin_19.02.2026.zip)  
Hyper-V Memory Manager plugin for volatility. [Download](https://github.com/gerhart01/Hyper-V-Tools/releases/download/v1.0.20260219/Hyper-V.Memory.Manager.plugin.for.volatility.v1.0.20260219.zip)  
HyperViews.                                   [Download](https://github.com/gerhart01/Hyper-V-Tools/tree/main/HyperViews)  

Also SDK for working with Hyper-V VM memory is available  

Hyper-V Memory Manager module for Powershell. [Link](https://github.com/gerhart01/Hyper-V-Tools/tree/main/HvlibPowershell)  
Hyper-V Memory Manager module for Python.     [Link](https://github.com/gerhart01/LiveCloudKd/tree/master/LiveCloudKdPy)  
Hyper-V Memory Manager module for C#.         [Link](https://github.com/gerhart01/LiveCloudKd/tree/master/hvlibdotnet)  
Hyper-V Memory Manager library API for C.     [Link](https://github.com/gerhart01/LiveCloudKd/tree/master/LiveCloudKdSdk)  
Hyper-V Memory Manager library API for Rust.  [Link](https://github.com/gerhart01/LiveCloudKd/tree/master/LiveCloudKdRs)     

Projects for building in one solution         [Link](https://gitlab.com/hvlib/sdk)  

Methods for accessing guest Hyper-V VM memory: 
```
 ReadInterfaceWinHv - uses Hyper-V hypercall HvReadGPA for reading guest OS memory. Slow, but robust method; 
 ReadInterfaceHvmmDrvInternal - read data directly from kernel memory. Faster, than ReadInterfaceWinHv, but uses undocumented structures. The default reading method is ReadInterfaceHvmmDrvInternal.

 WriteInterfaceWinHv - uses Hyper-V hypercall HvWriteGPA for writing to guest OS memory.
 WriteInterfaceHvmmDrvInternal - write data directly to kernel memory. Faster, than WriteInterfaceWinHv, but uses undocumented structures. The default writing method is WriteInterfaceHvmmDrvInternal.
```

Methods for accessing local operating system memory:
```
 ReadInterfaceLocal - uses for reading data from local operation system memory  
 WriteInterfaceLocal - uses for writing data to local operation system memory  
```

LiveCloudKd was tested on WinDBG from WDK 1809 - 26H2 on
```
Windows Server 2025
Windows Server 2022 
Windows Server 2019  
Windows Server 2016 
Windows 11
Windows 10
```
and some preview versions of Windows 11 and Windows Server vNext.

Configure symbol path for WinDBG:

```powershell 
$folder = "C:\Symbols"
New-Item -Type Directory $folder
compact /c /i /q /s:$folder
$symbol_path = "SRV*$folder*https://msdl.microsoft.com/download/symbols;"+
"SRV*$folder*https://chromium-browser-symsrv.commondatastorage.googleapis.com;"+
"SRV*$folder*https://download.amd.com/dir/bin;"+
"SRV*$folder*https://driver-symbols.nvidia.com/;"+
"SRV*$folder*https://software.intel.com/sites/downloads/symbols/;"+
"SRV*$folder*https://ctxsym.citrix.com/symbols;"+
"SRV*$folder*https://symbols.nuget.org/download/symbols"
[Environment]::SetEnvironmentVariable("_NT_SYMBOL_PATH",$symbol_path,
"Machine")

```

for Hyper-V VMs enough:

```powershell  
$folder = "C:\Symbols"
New-Item -Type Directory $folder
compact /c /i /q /s:$folder
$symbol_path = "SRV*$folder*https://msdl.microsoft.com/download/symbols";
"SRV*$folder*https://driver-symbols.nvidia.com/;"+
"SRV*$folder*https://download.amd.com/dir/bin"
[Environment]::SetEnvironmentVariable("_NT_SYMBOL_PATH",$symbol_path,
"Machine")

```

For launch:

1. Extract distributive to folder and specify path to WinDBG in HvlibSettingsEditor.exe (in cfg folder) or RegParam.reg, apply it or use /y command line parameter.
    Also, LiveCloudKd can find a path to WinDBG, if it was installed with Windows WDK or SDK.
2. Install Visual Studio 2026 runtime libraries [Link](https://aka.ms/vs/17/release/vc_redist.x64.exe), if it necessary in your environment.
3. Start LiveCloudKd.exe with local administrator privileges.
4. Choose a Hyper-V virtual machine or local Windows for representation it's RAM as dump file.  
5. If you see message, that hvmm driver was blocked, try use that script for temporary disabling CI Policy: [Link](https://gist.github.com/gerhart01/f5b956bb7211b1f1f3f563347fe459d6) - it was tested on host OS, but without BitLocker. 
   Driver has kernel memory writing functions, therefore official signing is not impossible.

LiveCloudKd searches WinDBG in the next steps:

1. Directory, which specifying with /y parameter.

```
LiveCloudKd /y C:\Microsoft\WinDBG
```
2. Windows registry HKLM\Software\LiveCloudKd\Parameters\WinDbgPath key. See RegParam.key for instance. 
3. Standard Windows SDK\WDK or WinDBG (classic) installation folder (uses registry key for search that path or "windbgx" command).
4. If the previous result was not successful, LiveCloudKd tries to run kd.exe, windbg.exe or windbgx from the same folder.

Performance comparison with LiveKd from Sysinternals Suite (LiveCloudKd is more performance about 1000 times using ReadInterfaceHvmmDrvInternal interface for reading memory):

![](images/image03.png)

You can view Windows Secure Kernel address space in static mode of Hyper-V VM with VBS enabled option in guest OS.

1. Launch Hyper-V VM with guest OS VBS enable;  
2. Launch LiveCloudKd in EXDI mode;  
3. Enter ".reload /f securekernel.exe=addr" or ".reload /f securekernella57.exe=addr" to get securekernel symbols information. You can see Secure Kernel image base address in output window.

![](images/image04.png)

LiveCloudKd options:

``` 
Usage: LiveCloudKd.exe [/a {0-6}][/b][/m {0-2}][/n {0-9}][/o path][/p][/s][/v {0-2}][/w][/y <path to directory with WinDBG>][/?]
      /a        Pre-selected action.
                   0 - Live kernel debugging
                   1 - Start EXDI plugin (WinDBG)
                   2 - Produce a linear physical memory dump
                   3 - Produce a Microsoft full memory crash dump
                   4 - Dump guest OS memory chunk
                   5 - Dump RAW guest OS memory (without KDBG scanning)
                   6 - Resume VM
      /b        Close LiveCloudKd automatically after exiting from kd or WinDBG.
      /f        Force to freeze virtual CPUs of selected virtual machine
      /m        Memory access type.
                   0 - Hypercalls (HvReadGPA and HvWriteGPA)
                   1 - Raw memory
                   2 - Local OS
      /n        Pre-selected number of VM.
      /o        Destination path for the output file (Action 2 - 5).
      /p        Pause partition.
      /s 		    Skip Hyper-V guest VMs pages (for local debugging)
      /v        Verbose output.
      /w        Run WinDBG (classic) instead of kd (kd is the default).
      /y        Set path to WinDBG (classic) or WinDBG (for start EXDI plugin).
      /?        Print this help
``` 

EXDI module can get instructions to write some bytes to Hyper-V virtual machine memory from WinDBG engine (depending on the WinDBG or WinDBG (classic) version), therefore writing memory capabilities are disabled by default.
To enable it enter the command:

```
wrmsr 0x1112 1
```

disable
```
wrmsr 0x1112 0
```

Project uses:
  * diStorm3 library (BSD license) by [Gil Dabah](https://x.com/_arkon): [Distorm project](https://github.com/gdabah/distorm).  
  * Singularity OS header files from Microsoft: [Project](https://www.microsoft.com/en-us/research/project/singularity/publications/), [Download link](https://github.com/lastweek/source-singularity).  
  * Some definitions from [Hypervisor Development Kit](https://github.com/ionescu007/hdk) by [Alex Ionescu](https://x.com/aionescu).    
  * WinPMEM driver example [WinPMEM](https://github.com/Velocidex/WinPmem)  
  * SAST Tools [PVS-Studio](https://pvs-studio.com/pvs-studio/?utm_source=website&utm_medium=github&utm_campaign=open_source) - static code analyzer for Enterprise (C, C++, C#, Go, and Java) and Web (JS and TS) development.

[License to Hyper-V Memory Manager library](https://github.com/gerhart01/LiveCloudKd/blob/master/LiveCloudKdSdk/LICENSE.txt)

**Donation:**

**Crypto:** 
USDT 

**Network:**
Tron(TRC20) 

**Address:**
TAtXfWkNCpbjhguE3supZnT6kRE37owQgo 
 
![](images/image05.png)
