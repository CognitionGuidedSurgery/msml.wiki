MSML uses a lot of other libraries for his native operators and requires some Python packages for itself. 
You should start with cloning the repository in your directory of choice (e.g. $HOME/workspace)

    $ git clone https://github.com/CognitionGuidedSurgery/msml.git 

MSML needs C++ libs and Python libs. 

## Python libs 

You can simple execute following commands.  

    $ cd msml  # change directory to msml root
    $ sudo pip install -r requirements.txt # system wide installation

or 

    $ cd msml  # change directory to msml root
    $ pip install --user -r requirements.txt # user installation (preferred)

or you can install the python libs into an virtual environment. Probably the installation of lxml fails, because of missing libxml-dev headers. You can install it the headers or the precompiled version from your distribution: 

    $ sudo apt-get install python-lxml

## Operators Requirements

You only need Swig, Python, Boost and VTK to run MSML. However, more operators can be unlocked by installing the appropriate 3rd party libs.

0. Install Python, Swig and Boost.

        $ sudo apt-get install python-dev libboost-all-dev swig

1. You can install the VTK from your distribution 
      
        $  sudo apt-get install libvtk5.8 libvtk5-dev # UBUNTU
        $  sudo yum install VTK # fedora 

2. Tetgen 
 
        $ apt-get install tetgen libtet1.4-dev libtet1.4 #UBUNTU/DEBIAN

We recommend installing the newest version 1.5 from http://wias-berlin.de/software/tetgen/#Download.
Tetgen is in *non-free* repository under debian. Debian *Sid* has tetgen1.5.

3. VCG lib 
 
        $ apt-get install meshlab vcglib # UBUNTU/DEBIAN -> library ist header-only

4. CGAL 

    $ sudo apt-get install libcgal-dev

## Compiling the C++ operators

with cmake:

    $ cd <msml-project-dir>
    $ mkdir cbuild && cd cbuild
    $ cmake ../operators && make -j3 

with cmake-gui:

1. Start cmake-gui
2. Select the "operator" subdirectory of the msml repository as the source folder, choose build folder
3. Press configure, choose generator, then generate makefiles
4. Build with the chosen system (e.g. just type "make" in the build folder when using unix makefiles)

