Install [Anaconda](https://repo.anaconda.com/archive/Anaconda3-2021.05-Windows-x86_64.exe) with Python 3.8.8 to an installation folder (e.g. C:\ProgramData) and make sure to do it for Just Me and check the checkbox with the PATH environment vaiable.

Create PYTHONNET_PYDLL environment variable to the location of your python dll in your installation (e.g. C:\ProgramData\anaconda3\python3.dll)
Create PYTHONHOME environment variable to the location of your python installation (e.g. C:\ProgramData\anaconda3)

Install following Python modules:
```sh
pip install quantconnect
pip install clr-loader
```