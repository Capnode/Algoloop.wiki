To run strategies in Python and do research with Jupyter, a compatible Python package must be installed on your computer.

Install [Anaconda](https://repo.anaconda.com/archive/Anaconda3-2022.10-Windows-x86_64.exe) with Python 3.9.13

- Make sure to do it for Just Me
- Select an installation folder (e.g. C:\ProgramData\anaconda3)
- Check "Add Anaconda3 to my PATH environment variable"

Install following Python modules in a command window:
```sh
pip uninstall -y numpy
pip install numpy==1.21.5
pip install quantconnect
pip install clr-loader==0.1.6
```

Install Jupyter support for C# kernel:
```sh
winget install Microsoft.DotNet.SDK.6
dotnet tool install -g --version 1 Microsoft.dotnet-interactive
dotnet interactive jupyter install
```