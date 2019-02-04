# C++ Development in PowerShell

This is how you configure PowerShell for C++ development so you can use Visual Studio Compiler.
Visual Studio Environment Variables are not exported in PowerShell by default.

0) Install Visual Studio from https://visualstudio.microsoft.com/ and make sure you've installed VC++
1) Open PowerShell as administrator and run the following commands:

```bash
set-executionpolicy unrestricted
Install-Module -Name PSCX -AllowClobber
Install-Module -Name VSSetup -AllowClobber
Import-VisualStudioVars 2017 amd64
```

Now you can use Visual Studio Compiler and tools like Buck will be able to pick up your toolchain.
As `Import-VisualStudioVars 2017 amd64` is not exporting the environment variables permanently you will need to rerun this command on every new PowerShell session.
 
```bash
Import-VisualStudioVars 2017 amd64
cd path/to/project
buck build :app
```

