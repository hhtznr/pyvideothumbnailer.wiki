**Pyhton Video Thumbnailer** is a command line tool for creating video preview thumbnails. It can be used to create preview images of individual video files, videos located in a directory and optionally its subdirectories. It is based on [MoviePy](https://github.com/Zulko/moviepy), [MediaInfo](https://github.com/sbraz/pymediainfo) and the PIL fork [Pillow](https://python-pillow.org/).

This is an example of a preview thumbnails image of [Big Buck Bunny](https://peach.blender.org/):
![Preview thumbnails of Big Buck Bunny](https://user-images.githubusercontent.com/57875126/85954339-05562580-b977-11ea-84c8-971f9e824fa3.jpg)

The image was created using the built-in defaults with the exception of the header and timestamp font, which was set to _DejaVuSans.ttf_.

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

or to create thumbnails of all video files located in the current working directory:

`
pythonvideothumbnailer.py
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

## Parameters

### Order of precedence
Parameters are considered in the following order of precedence:
1. Command line arguments
2. Parameters specified in the configuration file [.pyvideothumbnailer.conf](https://github.com/hhtznr/pyvideothumbnailer/blob/master/.pyvideothumbnailer.conf) in the user's home directory
3. Built-in defaults

The video file name or the directory, where multiple videos are located, always need to be specified as parameter on the command line.

### Command line arguments
To print the list of command line arguments, run:

`
pythonvideothumbnailer.py --help
`

### Configuration file
The configuration file uses the INI syntax recognized by the Python [ConfigParser](https://docs.python.org/3/library/configparser.html). The parameters have the same names as the command line arguments, but use underscores `_` in place of dashes `-` between the words and have no leading dashes `--`. The parameters are organized into sections in square brackets `[SECTION]` and may not be defined outside of the respective section as they will not be recognized otherwise.

The sample configuration file [.pyvideothumbnailer.conf](https://github.com/hhtznr/pyvideothumbnailer/blob/master/.pyvideothumbnailer.conf) contains explanations on all parameters and the parameters commented out.

You need to take into account the following particularities of the ConfigParser syntax:
* String values may **not** be put into quotes.
* To define a Python value of `None`, meaning the parameter is explicitly not set, you need to declare it without assigning a value: `parameter =`.