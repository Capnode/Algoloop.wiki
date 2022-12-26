
To run strategies in Python and do research with Jupyter, a compatible Python package must be installed on your computer. 
- Install [Winget](https://www.microsoft.com/p/app-installer/9nblggh4nns1#activetab=pivot:overviewtab) from Microsoft Store (Windows10 only).
- Install Microsoft Visual C++ [Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) for 64bit Windows.
- Install [Anaconda](https://repo.anaconda.com/archive/Anaconda3-2022.10-Windows-x86_64.exe) with Python 3.9.13
> Make sure to do it for Just Me <br>
> Select an installation folder (e.g. C:\ProgramData\anaconda3) <br>
> Check "Add Anaconda3 to my PATH environment variable"

- Open a command window and do following commands:
```sh
pip uninstall -y numpy
pip install numpy==1.21.5
pip install quantconnect
pip install clr-loader==0.1.6
winget install Microsoft.DotNet.SDK.6
```
- Open a new command window and do following commands:
```sh
dotnet tool install -g --version 1.0.345202 Microsoft.dotnet-interactive
dotnet interactive jupyter install
```
