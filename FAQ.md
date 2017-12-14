## Installing UCSC command line programs

The PeakSegPipeline requires the following UCSC tools, which can be installed either as pre-compiled binaries or by compiling the source code.
- bigWigInfo
- bigWigToBedGraph
- bedToBigBed
- bedGraphToBigWig

### Install pre-compiled binaries

Check [this page](http://hgdownload.soe.ucsc.edu/admin/exe/) to see if UCSC has already compiled a binary for your system. For example I use Ubuntu on a machine with a 64-bit CPU, so that is the linux.x86_64 set of binaries. In the code below we download the binaries to ~/bin, so make sure that directory is on your PATH.

```
cd ~/bin
curl -OL http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/bigWigInfo
curl -OL http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/bigWigToBedGraph
curl -OL http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/bedToBigBed
curl -OL http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/bedGraphToBigWig
chmod a+x *
```

### Download and compile source code

Install by downloading and compiling the source code. Note the first line installs some development libraries, which are required.
```
sudo aptitude install libmysqlclient-dev uuid-dev
cd
if [ ! -e jksrc.zip ]; then curl -OL http://hgdownload.soe.ucsc.edu/admin/jksrc.zip;fi
rm -rf kent
unzip jksrc.zip
export MACHTYPE=$(uname -m)
mkdir -p ~/bin/$MACHTYPE
cd kent/src
make libs
cd utils
for util in bigWigToBedGraph bedToBigBed bigWigInfo bedGraphToBigWig; do
    cd $util
    make
    cd ..
done
```

Note that the binaries are installed to ~/bin/$MACHTYPE, so you will either have to add that directory to your PATH, or move the binaries to another directory on your PATH.

## Installing BerkeleyDB STL

If you see the following, you need to install BerkeleyDB STL headers, or tell R where to find them.

Ubuntu/g++
```
* installing *source* package ‘PeakSegPipeline’ ...
** libs
g++ -std=c++0x -I/home/thocking/lib64/R/include -DNDEBUG  -I/usr/local/include    -fpic  -g -O2 -c PeakSegFPOPLog.cpp -o PeakSegFPOPLog.o
PeakSegFPOPLog.cpp:10:26: error: dbstl_vector.h: No such file or directory
PeakSegFPOPLog.cpp: In function ‘int PeakSegFPOP_disk(char*, char*)’:
```

MacOS/clang++
```
* installing to library '/Library/Frameworks/R.framework/Versions/3.2/Resources/library'
* installing *source* package 'PeakSegPipeline' ...
** libs
clang++ -std=c++11 -I/Library/Frameworks/R.framework/Resources/include -DNDEBUG  -I/usr/local/include -I/usr/local/include/freetype2 -I/opt/X11/include    -fPIC  -Wall -mtune=core2 -g -O2 -c PeakSegFPOPLog.cpp -o PeakSegFPOPLog.o
PeakSegFPOPLog.cpp:10:10: fatal error: 'dbstl_vector.h' file not found
#include <dbstl_vector.h>
         ^
1 error generated.
make: *** [PeakSegFPOPLog.o] Error 1
ERROR: compilation failed for package 'PeakSegPipeline'
```

If you install BerkeleyDB STL to a standard directory, e.g. /usr/local, then you should be able to redo the package installation/compilation and everything should work fine. The easiest way to do this is with your system package manager, for example on Ubuntu the following commands install a C++ compiler and the BerkeleyDB STL development library.

```
sudo aptitude install build-essential libdb6.0++-dev libdb6.0-stl-dev

```

However if you don't have root, you may need to install BerkeleyDB STL to a non-standard directory, e.g. your home directory:
```
curl -OL http://download.oracle.com/berkeley-db/db-6.2.23.NC.tar.gz
tar xf db-6.2.23.NC.tar.gz
cd db-6.2.23.NC/build_unix
../dist/configure --prefix=$HOME --enable-stl
make
make install
```

In that case, you need to tell R where to find BerkeleyDB STL. The [R Installation and Administration Manual, section Customizing Package Compilation](https://cran.r-project.org/doc/manuals/R-admin.html#Customizing-package-compilation) explains that you can do this by putting the following code in your ~/.R/Makevars file.

MacOS/clang++
```
CPPFLAGS=-I${HOME}/include
LDFLAGS=-L${HOME}/lib
```

Ubuntu/g++
```
CPPFLAGS=-I${HOME}/include
LDFLAGS=-L${HOME}/lib -Wl,-rpath=${HOME}/lib
```

After you do that, you should see the following when you install PeakSegPipeline.

MacOS/clang++
```
* installing to library '/Library/Frameworks/R.framework/Versions/3.2/Resources/library'
* installing *source* package 'PeakSegPipeline' ...
** libs
clang++ -std=c++11 -I/Library/Frameworks/R.framework/Resources/include -DNDEBUG  -I/Users/wireless/include    -fPIC  -Wall -mtune=core2 -g -O2 -c PeakSegFPOPLog.cpp -o PeakSegFPOPLog.o
clang++ -std=c++11 -I/Library/Frameworks/R.framework/Resources/include -DNDEBUG  -I/Users/wireless/include    -fPIC  -Wall -mtune=core2 -g -O2 -c funPieceListLog.cpp -o funPieceListLog.o
clang++ -std=c++11 -I/Library/Frameworks/R.framework/Resources/include -DNDEBUG  -I/Users/wireless/include    -fPIC  -Wall -mtune=core2 -g -O2 -c interface.cpp -o interface.o
clang++ -std=c++11 -dynamiclib -Wl,-headerpad_max_install_names -undefined dynamic_lookup -single_module -multiply_defined suppress -L/Library/Frameworks/R.framework/Resources/lib -L/Users/wireless/lib -o PeakSegPipeline.so PeakSegFPOPLog.o funPieceListLog.o interface.o -ldb_stl -F/Library/Frameworks/R.framework/.. -framework R -Wl,-framework -Wl,CoreFoundation
installing to /Library/Frameworks/R.framework/Versions/3.2/Resources/library/PeakSegPipeline/libs
** R
** preparing package for lazy loading
** help
*** installing help indices
** building package indices
** testing if installed package can be loaded
* DONE (PeakSegPipeline)
```

Ubuntu/g++
```
* installing to library ‘/gs/home/thocking/lib64/R/library’
* installing *source* package ‘PeakSegPipeline’ ...
** libs
g++ -std=c++0x -I/home/thocking/lib64/R/include -DNDEBUG  "-I/home/thocking/include"    -fpic  -g -O2 -c PeakSegFPOPLog.cpp -o PeakSegFPOPLog.o
g++ -std=c++0x -I/home/thocking/lib64/R/include -DNDEBUG  "-I/home/thocking/include"    -fpic  -g -O2 -c funPieceListLog.cpp -o funPieceListLog.o
g++ -std=c++0x -I/home/thocking/lib64/R/include -DNDEBUG  "-I/home/thocking/include"    -fpic  -g -O2 -c interface.cpp -o interface.o
g++ -std=c++0x -shared -L/home/thocking/lib -Wl,-rpath=/home/thocking/lib -o PeakSegPipeline.so PeakSegFPOPLog.o funPieceListLog.o interface.o -ldb_stl
installing to /gs/home/thocking/lib64/R/library/PeakSegPipeline/libs
** R
** preparing package for lazy loading
** help
*** installing help indices
** building package indices
** testing if installed package can be loaded
* DONE (PeakSegPipeline)
```

### What is the problem with my labels file?

#### Labels file with no sample groups

The following is incorrect because there are positive labels with no
sample groups.

```
chr2L:72,965-73,182 peakStart
chr2L:74,242-74,305 peakEnd
chr2L:75,000-76,000 noPeaks
```

For example the following is OK, because each positive label has two
sample groups labeled as up (no sample groups should be present for
negative/noPeaks labels).

```
chr2L:72,965-73,182 peakStart monocyte bcell
chr2L:74,242-74,305 peakEnd monocyte bcell
chr2L:75,000-76,000 noPeaks
```

### What should I see when running test-pipeline-input.R?

See [test-pipeline-input](test-pipeline-input).
