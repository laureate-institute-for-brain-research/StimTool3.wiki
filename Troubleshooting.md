# Troubleshooting
This page contains various troubleshooting information when running StimTool3

## ModuleNotFoundError: No module named 'labjack'
This error occurs when because your computer does nto have ljm library installed.
This is used for the NPU task when controlling the schock device using the [Labjack T4](https://labjack.com/products/t4) module.

*Solution*:

You must install the labjack-ljm pip package throuc psychopy's python version.
Run this line in the command prompt:

`C:\Users\user> "C:\Program Files\PsychoPy\python.exe" -m pip install labjack-ljm`
