Install [Anaconda](https://repo.anaconda.com/archive/Anaconda3-2021.05-Windows-x86_64.exe) with Python 3.8.8 and make sure it is included in PATH environment vaiable.

Create PYTHONNET_PYDLL environment variable to the location of your python dll in your installation (e.g. C:\Dev\Python368\python36.dll or C:\Anaconda3\python36.dll):
Create PYTHONHOME environment variable to the location of your python installation (e.g. C:\Dev\Python368 or C:\Anaconda3):

Install following Python modules:
```sh
pip install quantconnect
pip install clr-loader
```