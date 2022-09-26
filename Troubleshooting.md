# Troubleshooting
This page contains various troubleshooting information when running StimTool3

## ModuleNotFoundError: No module named 'labjack'
This error occurs when because your computer does nto have ljm library installed.
This is used for the NPU task when controlling the schock device using the [Labjack T4](https://labjack.com/products/t4) module.

*Solution*:
If you don't plan on using NPU task, you can simply comment out the module like so in *StimTool.py*
```python
.
.
# import NPU.NPU  // comment out Line 50
.
.
.
# 'NPU':NPU.NPU, // comment out line 89
.
.
```