To run strategies in Python and do research with Jupyter, a compatible Python package must be installed. The package and instructions below is verified to work.

Install [Anaconda](https://repo.anaconda.com/archive/Anaconda3-2021.05-Windows-x86_64.exe) with Python 3.8.8

Install [Anaconda](https://repo.anaconda.com/archive/Anaconda3-2022.05-Windows-x86_64.exe) with Python 3.9

- Select an installation folder (e.g. C:\ProgramData\anaconda3)
- Make sure to do it for Just Me
- Check the checkbox with the PATH environment vaiable

Install following Python modules:
```sh
pip install quantconnect
pip install clr-loader
```

Install Jupyter support for C# kernel:
```sh
pip install jupyterlab
dotnet tool install -g Microsoft.dotnet-interactive
dotnet interactive jupyter install
jupyter kernelspec list
```