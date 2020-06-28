**Pyhton Video Thumbnailer** is a command line tool for creating video preview thumbnails. It can be used to create preview images of individual video files, videos located in a directory and optionally its subdirectories. It is based on [MoviePy](https://github.com/Zulko/moviepy), [MediaInfo](https://github.com/sbraz/pymediainfo) and the PIL fork [Pillow](https://python-pillow.org/).

# Installation
[Python 3](https://www.python.org/downloads/) needs to be installed in order to run Pyhton Video Thumbnailer. If not found as packages in the repository of your Linux distro, the dependencies [MoviePy](https://github.com/Zulko/moviepy), [MediaInfo](https://github.com/sbraz/pymediainfo) and [Pillow](https://python-pillow.org/) can be installed using the _Python Package Installer_:

`
pip3 install moviepy pymediainfo Pillow
`

All code of Python Video Thumbnailer is contained in the file `pyvideothumbnailer.py`. It can be placed in `/usr/local/bin` or another directory on the system PATH variable and be made executable. Alternatively, it can be invoked by supplying its path as argument to the Python interpreter `python3`.

The optional configuration file `.pyvideothumbnailer.conf` needs to be placed in the user's home directory.