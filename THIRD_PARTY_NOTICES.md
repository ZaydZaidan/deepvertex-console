# Third-party notices

Manta Mission Console includes or uses these third-party components. Their terms continue to apply independently of Manta's PolyForm Strict license.

| Component | License and source |
| --- | --- |
| Qt 6.12 | LGPL-3.0-or-later for the used runtime libraries. [Qt 6.12 source archives](https://download.qt.io/archive/qt/6.12/6.12.0/single/) |
| Qt for Python 6.12 and Shiboken | LGPL-3.0-or-later for the used bindings. [Qt for Python 6.12 source](https://code.qt.io/cgit/pyside/pyside-setup.git/tag/?h=v6.12.0) |
| FFmpeg | Windows includes a standalone LGPL-2.1-or-later FFmpeg 8.1.4 executable. The installer includes the matching unmodified source and build recipe under `third-party/ffmpeg`. Ubuntu uses the operating system package. [FFmpeg project](https://ffmpeg.org/) |
| PyGObject and GStreamer | LGPL-2.1-or-later. Ubuntu uses GStreamer runtime plug-ins from the Ubuntu archive. [PyGObject](https://gitlab.gnome.org/GNOME/pygobject), [GStreamer](https://gstreamer.freedesktop.org/src/) |
| pymavlink | LGPL-3.0-or-later. [pymavlink source](https://github.com/ArduPilot/pymavlink) |
| NumPy | BSD-3-Clause. [NumPy source](https://github.com/numpy/numpy) |
| pygame and python-evdev | pygame is LGPL-2.1-or-later and python-evdev is BSD-3-Clause. [pygame](https://github.com/pygame/pygame), [python-evdev](https://github.com/gvalkov/python-evdev) |
| Paramiko | LGPL-2.1-or-later. [Paramiko source](https://github.com/paramiko/paramiko) |
| DeepVertex Sans | SIL Open Font License 1.1. Derived from [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans). The license ships with the fonts. |

Qt is loaded through separate runtime libraries in `_internal`. You may replace these libraries with compatible modified builds and reverse engineer the application as needed to debug those modifications under the LGPL. For licenses or corresponding upstream sources, contact founder@deepvertex.asia.
