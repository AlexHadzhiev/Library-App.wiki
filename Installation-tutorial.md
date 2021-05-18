# Installing the components and then compiling!
### Make sure to have C11(ISO/IEC 9899:2011) and GCC version 9.3.0 or newer installed on your system! 
## MuPDF
### How to download:
The latest development source is available directly from the git repository:

```
git clone --recursive git://git.ghostscript.com/mupdf.git
```

In the mupdf directory, update the third party libraries:

```
git submodule update --init
```

### Compiling on Linux
If you are compiling from source you will need several third party libraries: freetype2, jbig2dec, libjpeg, openjpeg, and zlib. These libraries are contained in the source archive. If you are using git, they are included as git submodules.

You will also need the X11 headers and libraries if you're building on Linux. These can typically be found in the xorg-dev package. Alternatively, if you only want the command line tools, you can build with HAVE_X11=no.

The new OpenGL-based viewer also needs OpenGL headers and libraries. If you're building on Linux, install the mesa-common-dev, libgl1-mesa-dev packages, and libglu1-mesa-dev packages. You'll also need several X11 development packages: xorg-dev, libxcursor-dev, libxrandr-dev, and libxinerama-dev. To skip building the OpenGL viewer, build with HAVE_GLUT=no.

To install the viewer, command line tools, libraries, and header files on your system:

```
make prefix=/usr/local install
```

To install only the command line tools, libraries, and headers invoke make like this:

```
make HAVE_X11=no HAVE_GLUT=no prefix=/usr/local install
```


## MariaDB
Make sure to install the MariaDB service from your terminal via the commands listed below, after which you can look over at this wiki for detailed setup info!

https://wiki.archlinux.org/title/MariaDB

### Installing on Fedora
```
sudo dnf install mariadb mariadb-server
```

### Installing on Debian/Ubuntu
```
sudo apt install mariadb-client mariadb-server
```

### Installing on Linux Mint
```
sudo apt install mariadb-server
```

### Installing on Arch Linux/Manjaro
```
sudo pacman -Sy mariadb
```
after which
```
mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```

## ncurses Library

### Installing on Fedora
```
sudo yum install ncurses-devel
```

### Installing on Debian/Ubuntu/Linux Mint
```
sudo apt-get install libncurses5-dev libncursesw5-dev
```

### Installing on Arch Linux/Manjaro
```
sudo pacman -Sy ncurses
```

## Installing and compiling
When you are done setting up the dependencies just download the repo, in the terminal navigate to the folder where it has been downloaded and then enter the following command
```
sudo make install
``` 
**And there you have it! Enjoy using our little library app!**