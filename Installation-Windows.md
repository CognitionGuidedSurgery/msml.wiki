#Installation Windows
MSML uses a lot of other libraries for his native operators and requires some Python packages for itself. 
You should start with cloning the repository in your directory of choice 
    > git clone https://github.com/CognitionGuidedSurgery/msml.git 


## Building the MSML Operators
Requires Visual Studio (tested version: Visual Studio 2010)
* Download and install CMake (tested version 2.8.11.2)
* Download and install Boost (tested version: http://sourceforge.net/projects/boost/files/boost-binaries/1.55.0-build2/ - compatible with Python 2.7.5)
* Download and build VTK with CMake (version 5.10.1 tested - 6.x does not work yet) http://www.vtk.org/files/release/5.10/vtk-5.10.1.zip
* Download and build CGAL with CMake (version 4.3 tested)  https://gforge.inria.fr/frs/download.php/32993/CGAL-4.3-Setup.exe
* Download and build Tetgen with CMake (version 1.5 tested)  http://wias-berlin.de/software/tetgen/1.5/src/tetgen1.5.0.zip
* Download VCG via SVN (https://svn.code.sf.net/p/vcg/code/trunk/vcglib)
* Use CMake to configure and generate the MSML visual studio .sln file

1. Start cmake-gui
2. Select the "operator" subdirectory of the msml repository as the source folder, choose build folder
3. Press configure, choose generator, then generate makefiles
4. Build with the chosen system (e.g. just type "make" in the build folder when using unix makefiles)

## Configure the Python enviroment
* Download and install Python (take care for boost compatibility, version 2.7.5 tested) http://www.python.org/ftp/python/2.7.5/python-2.7.5.amd64.msi
* Download and install Eclipse (Kepler Service Release 1 tested) http://artfiles.org/eclipse.org//technology/epp/downloads/release/kepler/SR1/eclipse-standard-kepler-SR1-win32-x86_64.zip
* Download and copy Pydev to eclipse folder (http://sourceforge.net/projects/pydev/files/pydev/PyDev%203.3.3/ tested)
* Use PIP or easy_install to install required python packages (see requirements.txt)
  

