To run strategies in Python and do research with Jupyter, a compatible Python package must be installed.

Install [Anaconda](https://repo.anaconda.com/archive/Anaconda3-2022.05-Windows-x86_64.exe) with Python 3.9.12

- Make sure to do it for Just Me
- Select an installation folder (e.g. C:\ProgramData\anaconda3)
- Check "Add Anaconda3 to my PATH environment variable"

Install following Python modules:
```sh
pip install quantconnect
pip install clr-loader
```

Install .NET SDK:
```sh
winget install Microsoft.DotNet.SDK.6
```

Install Jupyter support for C# kernel in an new window:
```sh
dotnet tool install -g Microsoft.dotnet-interactive
dotnet interactive jupyter install
```