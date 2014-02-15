```sh
#!/bin/bash

BASE=tetgen1.5.0
DLNAME=$BASE.tar.gz
WD=$(pwd)

wget  http://wias-berlin.de/software/tetgen/1.5/src/$DLNAME
tar xvfz $DLNAME

mkdir build
cd build
cmake ../$BASE
make -j 3
```