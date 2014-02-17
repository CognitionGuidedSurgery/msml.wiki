MSML uses a lot of other libraries for his native operators and requires some Python packages for itself. 
You should start with cloning the repository in your directory of choice (e.g. $HOME/workspace)

    $ git clone https://github.com/CognitionGuidedSurgery/msml.git 

MSML needs C++ libs and Python libs. 

## python libs 

You can simple execute following commands.  

    $ cd msml  # change directory to msml root
    $ sudo pip install -r requirements.txt # system wide installation

or 

    $ cd msml  # change directory to msml root
    $ pip install --user -r requirements.txt # user installation (preferred)

or you can install the python libs into an virtual environment. Probably the installation of lxml fails, because of missing libxml-dev headers. You can install it the headers or the precompiled version from your distribution: 

    $ sudo apt-get install python-lxml

## Operators Requirements

You do not need to install all C++ libs. It just depends on the operators you want to use. 

0. 

    $ sudo apt-get install python-dev libboost-all-dev

1. VTK  is mandatory and needed from msml 
   You can install the VTK from your distribution 
      
        $  sudo apt-get install libvtk5.8 libvtk5-dev # UBUNTU
        $  sudo yum install VTK # fedora 

2. Tetgen 
 
        $ apt-get install tetgen libtet1.4-dev libtet1.4 #UBUNTU/DEBIAN

3. VCG lib 
 
        $ apt-get install meshlab vcglib # UBUNTU/DEBIAN -> library ist header-only

4. CGAL (apt-get install CGAL ?), bisher nur unter Windows getestet

    $ sudo apt-get install libcgal-dev
 
   - CGAL_USE_VTK in CMake setzen. Image_3.cpp, zeile 202 patchen: 
     int vtk_type = vtk_image->GetPointData()->GetScalars()->GetDataType();
Die linux Bibliothekennamen sind noch ohne Gewähr -> bitte testen und korrigieren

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

