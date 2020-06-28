**Pyhton Video Thumbnailer** is a command line tool for creating video preview thumbnails. It can be used to create preview images of individual video files, videos located in a directory and optionally its subdirectories. It is based on [MoviePy](https://github.com/Zulko/moviepy), [MediaInfo](https://github.com/sbraz/pymediainfo) and the PIL fork [Pillow](https://python-pillow.org/).

# Installation
[Python 3](https://www.python.org/downloads/) needs to be installed in order to run Pyhton Video Thumbnailer. If not found as packages in the repository of your Linux distro, the dependencies [MoviePy](https://github.com/Zulko/moviepy), [MediaInfo](https://github.com/sbraz/pymediainfo) and [Pillow](https://python-pillow.org/) can be installed using the _Python Package Installer_:

`
pip3 install moviepy pymediainfo Pillow
`

All code of Python Video Thumbnailer is contained in the file [pyvideothumbnailer.py](https://github.com/hhtznr/pyvideothumbnailer/blob/master/pyvideothumbnailer.py). It can be placed in `/usr/local/bin` or another directory on the system PATH variable and be made executable. Alternatively, it can be invoked by supplying its path as argument to the Python interpreter `python3`.

The optional configuration file [.pyvideothumbnailer.conf](https://github.com/hhtznr/pyvideothumbnailer/blob/master/.pyvideothumbnailer.conf) needs to be placed in the user's home directory.

# Usage
## Quick start
Python Video Thumbnailer has meaningful defaults. So you can just start creating your first preview thumbnails image of an individual video file by invoking:
`
pythonvideothumbnailer.py [VIDEO FILE]
`


or to create thumbnails of all video files located in a directory:

`
pythonvideothumbnailer.py [DIRECTORY CONTAINING VIDEOS]
`


or in case that you want to create previews of videos in subdirectories as well:

`
pythonvideothumbnailer.py --recursive [DIRECTORY CONTAINING VIDEOS]
`

If not requested otherwise using the option `--override-existing`, Python Video Thumbnailer will never overwrite any existing image files with the same file name as the image files that it would create.