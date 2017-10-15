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

````
chr2L:72,965-73,182 peakStart
chr2L:74,242-74,305 peakEnd
chr2L:75,000-76,000 noPeaks
```

For example the following is OK, because each positive label has two
sample groups labeled as up (no sample groups should be present for
negative/noPeaks labels).

````
chr2L:72,965-73,182 peakStart monocyte bcell
chr2L:74,242-74,305 peakEnd monocyte bcell
chr2L:75,000-76,000 noPeaks
```

### What should the test output look like?

```
tdhock@recycled:~/R/PeakSegPipeline(master)$ R --no-save < tests/testthat/test-pipeline-demo.R 

R version 3.4.1 (2017-06-30) -- "Single Candle"
Copyright (C) 2017 The R Foundation for Statistical Computing
Platform: i686-pc-linux-gnu (32-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under certain conditions.
Type 'license()' or 'licence()' for distribution details.

  Natural language support but running in an English locale

R is a collaborative project with many contributors.
Type 'contributors()' for more information and
'citation()' on how to cite R or R packages in publications.

Type 'demo()' for some demos, 'help()' for on-line help, or
'help.start()' for an HTML browser interface to help.
Type 'q()' to quit R.

> library(testthat)
> library(PeakSegPipeline)
> library(data.table)
> context("demo")
> 
> download.to <- function
+ (u, f, writeFun=if(grepl("bigWig", f))writeBin else writeLines){
+   if(!file.exists(f)){
+     require(httr)
+     f.dir <- dirname(f)
+     dir.create(f.dir, showWarnings=FALSE, recursive=TRUE)
+     request <- GET(u)
+     stop_for_status(request)
+     writeFun(content(request), f)
+   }
+ }
> 
> ## Download bigWig files from github.
> bigWig.part.vec <- c(
+   "Input/MS010302",
+   "bcell/MS010302",
+   "Input/MS002202",
+   "kidney/MS002202",
+   "Input/MS026601",
+   "bcell/MS026601",
+   "Input/MS002201",
+   "kidney/MS002201"
+     )
> label.txt <- "
+ chr10:33,061,897-33,162,814 noPeaks
+ chr10:33,456,000-33,484,755 peakStart kidney
+ chr10:33,597,317-33,635,209 peakEnd kidney
+ chr10:33,662,034-33,974,942 noPeaks
+ 
+ chr10:35,182,820-35,261,001 noPeaks
+ chr10:35,261,418-35,314,654 peakStart bcell kidney
+ chr10:35,343,031-35,398,459 peakEnd bcell kidney
+ 
+ chr10:38,041,023-38,102,554 noPeaks
+ chr10:38,296,008-38,307,179 peakStart bcell kidney
+ chr10:38,379,045-38,391,967 peakStart bcell kidney
+ chr10:38,404,899-38,412,089 peakEnd bcell kidney
+ chr10:38,413,073-38,444,133 noPeaks
+ 
+ chr10:38,585,584-38,643,190 noPeaks
+ chr10:38,643,191-38,650,766 peakStart bcell kidney
+ chr10:38,731,066-38,750,574 peakEnd bcell kidney
+ chr10:38,750,960-38,790,663 noPeaks
+ 
+ chr10:38,807,475-38,815,200 noPeaks
+ chr10:38,815,201-38,816,355 peakStart bcell kidney Input
+ chr10:38,818,377-38,819,342 peakEnd bcell kidney Input
+ 
+ chr10:39,098,319-39,111,384 noPeaks
+ chr10:39,125,134-39,125,550 peakStart bcell kidney Input
+ chr10:39,125,594-39,126,266 peakEnd bcell kidney Input
+ chr10:39,126,866-39,140,858 noPeaks
+ "
> 
> ##test.data.dir <- file.path(Sys.getenv("HOME"), "PeakSegPipeline-test")
> test.data.dir <- file.path(tempdir(), "PeakSegPipeline-test")
> non.integer.dir <- file.path(test.data.dir, "non-integer")
> demo.dir <- file.path(test.data.dir, "demo")
> chrom.sizes.file <- tempfile()
> chrom.sizes <- data.table(chrom="chr10", bases=128616069)
> fwrite(chrom.sizes, chrom.sizes.file, sep="\t", col.names=FALSE)
> repos.url <- "https://raw.githubusercontent.com/tdhock/input-test-data/master/"
> for(bigWig.part in bigWig.part.vec){
+   suffix <- ifelse(grepl("MS026601|MS002201", bigWig.part), "/", "_/")
+   bigWig.file <- file.path(
+     non.integer.dir, "samples",
+     sub("/", suffix, bigWig.part), "coverage.bigWig")
+   bigWig.url <- paste0(repos.url, bigWig.part, ".bigwig")
+   download.to(bigWig.url, bigWig.file)
+   demo.bigWig <- sub("non-integer", "demo", bigWig.file)
+   if(!file.exists(demo.bigWig)){
+     dir.create(dirname(demo.bigWig), showWarnings=FALSE, recursive=TRUE)
+     bw.dt <- readBigWig(bigWig.file, "chr10", 0, 128616069)
+     out.dt <- data.table(chrom="chr10", bw.dt)
+     demo.bedGraph <- sub("bigWig", "bedGraph", demo.bigWig)
+     fwrite(out.dt, demo.bedGraph, sep="\t", col.names=FALSE)
+     system.or.stop(
+       paste("bedGraphToBigWig", demo.bedGraph, chrom.sizes.file, demo.bigWig))
+     unlink(demo.bedGraph)
+   }
+ }
Loading required package: httr
bedGraphToBigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bedGraph /tmp/RtmpWM4zxx/file6c6b2302d766 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig 
bedGraphToBigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bedGraph /tmp/RtmpWM4zxx/file6c6b2302d766 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig 
bedGraphToBigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bedGraph /tmp/RtmpWM4zxx/file6c6b2302d766 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig 
bedGraphToBigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bedGraph /tmp/RtmpWM4zxx/file6c6b2302d766 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig 
bedGraphToBigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bedGraph /tmp/RtmpWM4zxx/file6c6b2302d766 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig 
bedGraphToBigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bedGraph /tmp/RtmpWM4zxx/file6c6b2302d766 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig 
bedGraphToBigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bedGraph /tmp/RtmpWM4zxx/file6c6b2302d766 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig 
bedGraphToBigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bedGraph /tmp/RtmpWM4zxx/file6c6b2302d766 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig 
> 
> for(set.dir in c(non.integer.dir, demo.dir)){
+   labels.file <- file.path(set.dir, "labels", "some_labels.txt")
+   dir.create(dirname(labels.file), showWarnings=FALSE, recursive=TRUE)
+   writeLines(label.txt, labels.file)
+   problems.bed <- file.path(set.dir, "problems.bed")
+   unlink(problems.bed)
+   cat("chr10	60000	17974675
+ chr10	18024675	38818835
+ chr10	38868835	39154935
+ chr10	42746000	46426964
+ chr10	47529169	47792476
+ chr10	47892476	48055707
+ chr10	48105707	49095536
+ chr10	49195536	51137410
+ chr10	51187410	51398845
+ chr10	51448845	125869472
+ chr10	125919472	128616069
+ ", file=problems.bed)
+ }
> 
> ## Pipeline should raise error for non-integer data.
> system(paste("bigWigToBedGraph", bigWig.file, "/dev/stdout|head"))
chr10	33061000	33061017	0.3256
chr10	33061017	33061022	0.2442
chr10	33061022	33061029	0.1628
chr10	33061029	33061061	0.2442
chr10	33061061	33061079	0.3256
chr10	33061079	33061083	0.2442
chr10	33061083	33061100	0.3256
chr10	33061100	33061129	0.2442
chr10	33061129	33061130	0.1628
chr10	33061130	33061151	0.2442
> test_that("error for non-integer data in bigWigs", {
+   expect_error({
+     pipeline(non.integer.dir)
+   }, "non-integer data in")
+ })
Reading /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/labels/some_labels.txt
6 chunks, 23 label lines
labeled sample groups: kidney, bcell, Input
Wrote 23 labels to /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/bcell/MS026601/labels.bed
Wrote 23 labels to /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/Input/MS002201/labels.bed
Wrote 23 labels to /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/Input/MS026601/labels.bed
Wrote 23 labels to /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/kidney/MS002201/labels.bed
Read 11 problems from /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/problems.bed
No labels in /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/bcell_/MS010302/labels.bed 
Writing    1 /    8 samples 0 labels 0 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/bcell_/MS010302/problems
Writing    2 /    8 samples 23 labels 2 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/bcell/MS026601/problems
Writing    3 /    8 samples 23 labels 2 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/Input/MS002201/problems
No labels in /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/Input_/MS002202/labels.bed 
Writing    4 /    8 samples 0 labels 0 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/Input_/MS002202/problems
No labels in /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/Input_/MS010302/labels.bed 
Writing    5 /    8 samples 0 labels 0 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/Input_/MS010302/problems
Writing    6 /    8 samples 23 labels 2 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/Input/MS026601/problems
Writing    7 /    8 samples 23 labels 2 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/kidney/MS002201/problems
No labels in /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/kidney_/MS002202/labels.bed 
Writing    8 /    8 samples 0 labels 0 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/kidney_/MS002202/problems
Writing 11 jointProblems.bed.sh scripts.
Writing 5 chunks in /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/problems/chr10:18024675-38818835
Writing 1 chunks in /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/problems/chr10:38868835-39154935
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/bcell/MS026601/problems/chr10:18024675-38818835/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=18024675 -end=38818835 /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/non-integer/samples/bcell/MS026601/problems/chr10:18024675-38818835/coverage.bedGraph 
        chrom chromStart chromEnd coverage count.num.str count.int
     1: chr10   33061004 33061099   0.0652        0.0652         0
     2: chr10   33061099 33061104   0.1304        0.1304         0
     3: chr10   33061104 33061132   0.0652        0.0652         0
     4: chr10   33061132 33061147   0.1304        0.1304         0
     5: chr10   33061147 33061160   0.1956        0.1956         0
    ---                                                           
600813: chr10   38818830 38818831   0.3260         0.326         0
600814: chr10   38818831 38818832   0.2608        0.2608         0
600815: chr10   38818832 38818833   0.1956        0.1956         0
600816: chr10   38818833 38818834   0.1304        0.1304         0
600817: chr10   38818834 38818835   0.0652        0.0652         0
        count.int.str
     1:             0
     2:             0
     3:             0
     4:             0
     5:             0
    ---              
600813:             0
600814:             0
600815:             0
600816:             0
600817:             0
> unlink(non.integer.dir, recursive=TRUE, force=TRUE)
> 
> ## Pipeline should run to completion for integer count data.
> system(paste("bigWigToBedGraph", demo.bigWig, "/dev/stdout|head"))
chr10	33061000	33061017	4
chr10	33061017	33061022	3
chr10	33061022	33061029	2
chr10	33061029	33061061	3
chr10	33061061	33061079	4
chr10	33061079	33061083	3
chr10	33061083	33061100	4
chr10	33061100	33061129	3
chr10	33061129	33061130	2
chr10	33061130	33061151	3
> index.html <- file.path(demo.dir, "index.html")
> unlink(index.html)
> pipeline(demo.dir)
Reading /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/labels/some_labels.txt
6 chunks, 23 label lines
labeled sample groups: kidney, bcell, Input
Wrote 23 labels to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/labels.bed
Wrote 23 labels to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/labels.bed
Wrote 23 labels to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/labels.bed
Wrote 23 labels to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/labels.bed
Read 11 problems from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems.bed
No labels in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/labels.bed 
Writing    1 /    8 samples 0 labels 0 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems
Writing    2 /    8 samples 23 labels 2 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems
Writing    3 /    8 samples 23 labels 2 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems
No labels in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/labels.bed 
Writing    4 /    8 samples 0 labels 0 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems
No labels in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/labels.bed 
Writing    5 /    8 samples 0 labels 0 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems
Writing    6 /    8 samples 23 labels 2 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems
Writing    7 /    8 samples 23 labels 2 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems
No labels in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/labels.bed 
Writing    8 /    8 samples 0 labels 0 labeled problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems
Writing 11 jointProblems.bed.sh scripts.
Writing 5 chunks in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835
Writing 1 chunks in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:18024675-38818835/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=18024675 -end=38818835 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:18024675-38818835/coverage.bedGraph 
Next = 0, Inf mc.cores= 2 
   penalty  peaks     status fp fn
1:     Inf      0   feasible  0  9
2:       0 267197 infeasible 19  0
Next = 24.5534181335556 mc.cores= 2 
    penalty  peaks     status fp fn
1:      Inf      0   feasible  0  9
2: 24.55342  21220 infeasible 19  0
3:  0.00000 267197 infeasible 19  0
Next = 283.797603722271 mc.cores= 2 
     penalty  peaks     status fp fn
1:       Inf      0   feasible  0  9
2: 283.79760   4018 infeasible 18  0
3:  24.55342  21220 infeasible 19  0
4:   0.00000 267197 infeasible 19  0
Next = 1153.30521909104 mc.cores= 2 
      penalty  peaks     status fp fn
1:        Inf      0   feasible  0  9
2: 1153.30522    458 infeasible 15  0
3:  283.79760   4018 infeasible 18  0
4:   24.55342  21220 infeasible 19  0
5:    0.00000 267197 infeasible 19  0
Next = 5844.73653478824 mc.cores= 2 
      penalty  peaks     status fp fn
1:        Inf      0   feasible  0  9
2: 5844.73653     30   feasible  5  1
3: 1153.30522    458 infeasible 15  0
4:  283.79760   4018 infeasible 18  0
5:   24.55342  21220 infeasible 19  0
6:    0.00000 267197 infeasible 19  0
Next = 1860.96790754795, 62679.8356167496 mc.cores= 2 
       penalty  peaks     status fp fn
1:         Inf      0   feasible  0  9
2: 62679.83562      9   feasible  1  2
3:  5844.73653     30   feasible  5  1
4:  1860.96791    165   feasible 12  0
5:  1153.30522    458 infeasible 15  0
6:   283.79760   4018 infeasible 18  0
7:    24.55342  21220 infeasible 19  0
8:     0.00000 267197 infeasible 19  0
Next = 15935.9415152208, 171748.92185365 mc.cores= 2 
         penalty  peaks     status fp fn
 1:          Inf      0   feasible  0  9
 2: 171748.92185      2   feasible  1  8
 3:  62679.83562      9   feasible  1  2
 4:  15935.94152     17   feasible  4  1
 5:   5844.73653     30   feasible  5  1
 6:   1860.96791    165   feasible 12  0
 7:   1153.30522    458 infeasible 15  0
 8:    283.79760   4018 infeasible 18  0
 9:     24.55342  21220 infeasible 19  0
10:      0.00000 267197 infeasible 19  0
Next = 25916.3522674101, 103346.596097775 mc.cores= 2 
         penalty  peaks     status fp fn
 1:          Inf      0   feasible  0  9
 2: 171748.92185      2   feasible  1  8
 3: 103346.59610      6   feasible  2  4
 4:  62679.83562      9   feasible  1  2
 5:  25916.35227     12   feasible  2  1
 6:  15935.94152     17   feasible  4  1
 7:   5844.73653     30   feasible  5  1
 8:   1860.96791    165   feasible 12  0
 9:   1153.30522    458 infeasible 15  0
10:    283.79760   4018 infeasible 18  0
11:     24.55342  21220 infeasible 19  0
12:      0.00000 267197 infeasible 19  0
Next = 18979.0935404465, 75163.9481439628 mc.cores= 2 
         penalty  peaks     status fp fn
 1:          Inf      0   feasible  0  9
 2: 171748.92185      2   feasible  1  8
 3: 103346.59610      6   feasible  2  4
 4:  75163.94814      7   feasible  1  3
 5:  62679.83562      9   feasible  1  2
 6:  25916.35227     12   feasible  2  1
 7:  18979.09354     15   feasible  2  1
 8:  15935.94152     17   feasible  4  1
 9:   5844.73653     30   feasible  5  1
10:   1860.96791    165   feasible 12  0
11:   1153.30522    458 infeasible 15  0
12:    283.79760   4018 infeasible 18  0
13:     24.55342  21220 infeasible 19  0
14:      0.00000 267197 infeasible 19  0
Next = 16771.0706755891, 66904.8753290363 mc.cores= 2 
         penalty  peaks     status fp fn
 1:          Inf      0   feasible  0  9
 2: 171748.92185      2   feasible  1  8
 3: 103346.59610      6   feasible  2  4
 4:  75163.94814      7   feasible  1  3
 5:  66904.87533      8   feasible  1  2
 6:  62679.83562      9   feasible  1  2
 7:  25916.35227     12   feasible  2  1
 8:  18979.09354     15   feasible  2  1
 9:  16771.07068     16   feasible  2  1
10:  15935.94152     17   feasible  4  1
11:   5844.73653     30   feasible  5  1
12:   1860.96791    165   feasible 12  0
13:   1153.30522    458 infeasible 15  0
14:    283.79760   4018 infeasible 18  0
15:     24.55342  21220 infeasible 19  0
16:      0.00000 267197 infeasible 19  0
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:38868835-39154935/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=38868835 -end=39154935 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:38868835-39154935/coverage.bedGraph 
Next = 0, Inf mc.cores= 2 
   penalty peaks     status fp fn
1:     Inf     0   feasible  0  2
2:       0  9622 infeasible  4  0
Next = 50.2465165646698 mc.cores= 2 
    penalty peaks     status fp fn
1:      Inf     0   feasible  0  2
2: 50.24652   728 infeasible  4  0
3:  0.00000  9622 infeasible  4  0
Next = 612.080284113025 mc.cores= 2 
     penalty peaks     status fp fn
1:       Inf     0   feasible  0  2
2: 612.08028   109 infeasible  4  0
3:  50.24652   728 infeasible  4  0
4:   0.00000  9622 infeasible  4  0
Next = 3106.99950031415 mc.cores= 2 
      penalty peaks     status fp fn
1:        Inf     0   feasible  0  2
2: 3106.99950    14   feasible  2  0
3:  612.08028   109 infeasible  4  0
4:   50.24652   728 infeasible  4  0
5:    0.00000  9622 infeasible  4  0
Next = 16457.1586733762 mc.cores= 2 
       penalty peaks     status fp fn
1:         Inf     0   feasible  0  2
2: 16457.15867     4   feasible  1  0
3:  3106.99950    14   feasible  2  0
4:   612.08028   109 infeasible  4  0
5:    50.24652   728 infeasible  4  0
6:     0.00000  9622 infeasible  4  0
Next = 6473.41334868058, 41416.5219851154 mc.cores= 2 
       penalty peaks     status fp fn
1:         Inf     0   feasible  0  2
2: 41416.52199     2   feasible  1  2
3: 16457.15867     4   feasible  1  0
4:  6473.41335     6   feasible  1  0
5:  3106.99950    14   feasible  2  0
6:   612.08028   109 infeasible  4  0
7:    50.24652   728 infeasible  4  0
8:     0.00000  9622 infeasible  4  0
Next = 4935.7620804725, 19215.7465310906 mc.cores= 2 
        penalty peaks     status fp fn
 1:         Inf     0   feasible  0  2
 2: 41416.52199     2   feasible  1  2
 3: 19215.74653     3   feasible  1  0
 4: 16457.15867     4   feasible  1  0
 5:  6473.41335     6   feasible  1  0
 6:  4935.76208     9   feasible  1  0
 7:  3106.99950    14   feasible  2  0
 8:   612.08028   109 infeasible  4  0
 9:    50.24652   728 infeasible  4  0
10:     0.00000  9622 infeasible  4  0
Next = 4388.92422184849 mc.cores= 2 
        penalty peaks     status fp fn
 1:         Inf     0   feasible  0  2
 2: 41416.52199     2   feasible  1  2
 3: 19215.74653     3   feasible  1  0
 4: 16457.15867     4   feasible  1  0
 5:  6473.41335     6   feasible  1  0
 6:  4935.76208     9   feasible  1  0
 7:  4388.92422    11   feasible  1  0
 8:  3106.99950    14   feasible  2  0
 9:   612.08028   109 infeasible  4  0
10:    50.24652   728 infeasible  4  0
11:     0.00000  9622 infeasible  4  0
Next = 4041.45667829427 mc.cores= 2 
        penalty peaks     status fp fn
 1:         Inf     0   feasible  0  2
 2: 41416.52199     2   feasible  1  2
 3: 19215.74653     3   feasible  1  0
 4: 16457.15867     4   feasible  1  0
 5:  6473.41335     6   feasible  1  0
 6:  4935.76208     9   feasible  1  0
 7:  4388.92422    11   feasible  1  0
 8:  4041.45668    13   feasible  2  0
 9:  3106.99950    14   feasible  2  0
10:   612.08028   109 infeasible  4  0
11:    50.24652   728 infeasible  4  0
12:     0.00000  9622 infeasible  4  0
Next = 4079.79812847835 mc.cores= 2 
        penalty peaks     status fp fn
 1:         Inf     0   feasible  0  2
 2: 41416.52199     2   feasible  1  2
 3: 19215.74653     3   feasible  1  0
 4: 16457.15867     4   feasible  1  0
 5:  6473.41335     6   feasible  1  0
 6:  4935.76208     9   feasible  1  0
 7:  4388.92422    11   feasible  1  0
 8:  4079.79813    12   feasible  1  0
 9:  4041.45668    13   feasible  2  0
10:  3106.99950    14   feasible  2  0
11:   612.08028   109 infeasible  4  0
12:    50.24652   728 infeasible  4  0
13:     0.00000  9622 infeasible  4  0
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:18024675-38818835/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=18024675 -end=38818835 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:18024675-38818835/coverage.bedGraph 
Next = 0, Inf mc.cores= 2 
   penalty  peaks     status fp fn
1:     Inf      0   feasible  0  2
2:       0 149742 infeasible 19  0
Next = 30.8977226041752 mc.cores= 2 
    penalty  peaks     status fp fn
1:      Inf      0   feasible  0  2
2: 30.89772  20173 infeasible 19  0
3:  0.00000 149742 infeasible 19  0
Next = 203.031322139437 mc.cores= 2 
     penalty  peaks     status fp fn
1:       Inf      0   feasible  0  2
2: 203.03132   5516 infeasible 18  0
3:  30.89772  20173 infeasible 19  0
4:   0.00000 149742 infeasible 19  0
Next = 531.796056551322 mc.cores= 2 
     penalty  peaks     status fp fn
1:       Inf      0   feasible  0  2
2: 531.79606   1675   feasible 17  0
3: 203.03132   5516 infeasible 18  0
4:  30.89772  20173 infeasible 19  0
5:   0.00000 149742 infeasible 19  0
Next = 999.018285539382 mc.cores= 2 
     penalty  peaks     status fp fn
1:       Inf      0   feasible  0  2
2: 999.01829    381   feasible 15  0
3: 531.79606   1675   feasible 17  0
4: 203.03132   5516 infeasible 18  0
5:  30.89772  20173 infeasible 19  0
6:   0.00000 149742 infeasible 19  0
Next = 1967.3664429056 mc.cores= 2 
      penalty  peaks     status fp fn
1:        Inf      0   feasible  0  2
2: 1967.36644     62   feasible 11  0
3:  999.01829    381   feasible 15  0
4:  531.79606   1675   feasible 17  0
5:  203.03132   5516 infeasible 18  0
6:   30.89772  20173 infeasible 19  0
7:    0.00000 149742 infeasible 19  0
Next = 5501.91269379333 mc.cores= 2 
      penalty  peaks     status fp fn
1:        Inf      0   feasible  0  2
2: 5501.91269      9   feasible 11  0
3: 1967.36644     62   feasible 11  0
4:  999.01829    381   feasible 15  0
5:  531.79606   1675   feasible 17  0
6:  203.03132   5516 infeasible 18  0
7:   30.89772  20173 infeasible 19  0
8:    0.00000 149742 infeasible 19  0
Next = 21551.5845872503 mc.cores= 2 
       penalty  peaks     status fp fn
1:         Inf      0   feasible  0  2
2: 21551.58459      1   feasible  0  0
3:  5501.91269      9   feasible 11  0
4:  1967.36644     62   feasible 11  0
5:   999.01829    381   feasible 15  0
6:   531.79606   1675   feasible 17  0
7:   203.03132   5516 infeasible 18  0
8:    30.89772  20173 infeasible 19  0
9:     0.00000 149742 infeasible 19  0
Next = 9807.75458349267 mc.cores= 2 
        penalty  peaks     status fp fn
 1:         Inf      0   feasible  0  2
 2: 21551.58459      1   feasible  0  0
 3:  9807.75458      4   feasible  3  0
 4:  5501.91269      9   feasible 11  0
 5:  1967.36644     62   feasible 11  0
 6:   999.01829    381   feasible 15  0
 7:   531.79606   1675   feasible 17  0
 8:   203.03132   5516 infeasible 18  0
 9:    30.89772  20173 infeasible 19  0
10:     0.00000 149742 infeasible 19  0
Next = 15996.0427898673 mc.cores= 2 
        penalty  peaks     status fp fn
 1:         Inf      0   feasible  0  2
 2: 21551.58459      1   feasible  0  0
 3: 15996.04279      2   feasible  0  0
 4:  9807.75458      4   feasible  3  0
 5:  5501.91269      9   feasible 11  0
 6:  1967.36644     62   feasible 11  0
 7:   999.01829    381   feasible 15  0
 8:   531.79606   1675   feasible 17  0
 9:   203.03132   5516 infeasible 18  0
10:    30.89772  20173 infeasible 19  0
11:     0.00000 149742 infeasible 19  0
Next = 15259.9269488598 mc.cores= 2 
        penalty  peaks     status fp fn
 1:         Inf      0   feasible  0  2
 2: 21551.58459      1   feasible  0  0
 3: 15996.04279      2   feasible  0  0
 4: 15259.92695      3   feasible  2  0
 5:  9807.75458      4   feasible  3  0
 6:  5501.91269      9   feasible 11  0
 7:  1967.36644     62   feasible 11  0
 8:   999.01829    381   feasible 15  0
 9:   531.79606   1675   feasible 17  0
10:   203.03132   5516 infeasible 18  0
11:    30.89772  20173 infeasible 19  0
12:     0.00000 149742 infeasible 19  0
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:38868835-39154935/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=38868835 -end=39154935 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:38868835-39154935/coverage.bedGraph 
Next = 0, Inf mc.cores= 2 
   penalty peaks     status fp fn
1:     Inf     0   feasible  0  2
2:       0  8699 infeasible  4  0
Next = 45.2925989150244 mc.cores= 2 
   penalty peaks     status fp fn
1:     Inf     0   feasible  0  2
2: 45.2926   838 infeasible  4  0
3:  0.0000  8699 infeasible  4  0
Next = 428.553915677979 mc.cores= 2 
    penalty peaks     status fp fn
1:      Inf     0   feasible  0  2
2: 428.5539   163 infeasible  4  0
3:  45.2926   838 infeasible  4  0
4:   0.0000  8699 infeasible  4  0
Next = 1627.77978550044 mc.cores= 2 
     penalty peaks     status fp fn
1:       Inf     0   feasible  0  2
2: 1627.7798    30   feasible  1  0
3:  428.5539   163 infeasible  4  0
4:   45.2926   838 infeasible  4  0
5:    0.0000  8699 infeasible  4  0
Next = 751.354293948006, 5513.26613138291 mc.cores= 2 
     penalty peaks     status fp fn
1:       Inf     0   feasible  0  2
2: 5513.2661     6   feasible  1  0
3: 1627.7798    30   feasible  1  0
4:  751.3543    88 infeasible  3  0
5:  428.5539   163 infeasible  4  0
6:   45.2926   838 infeasible  4  0
7:    0.0000  8699 infeasible  4  0
Next = 982.97350795482, 17978.7661411003 mc.cores= 2 
      penalty peaks     status fp fn
1:        Inf     0   feasible  0  2
2: 17978.7661     2   feasible  1  1
3:  5513.2661     6   feasible  1  0
4:  1627.7798    30   feasible  1  0
5:   982.9735    51   feasible  2  0
6:   751.3543    88 infeasible  3  0
7:   428.5539   163 infeasible  4  0
8:    45.2926   838 infeasible  4  0
9:     0.0000  8699 infeasible  4  0
Next = 1212.02142617999, 8873.43933203904 mc.cores= 2 
       penalty peaks     status fp fn
 1:        Inf     0   feasible  0  2
 2: 17978.7661     2   feasible  1  1
 3:  8873.4393     3   feasible  1  0
 4:  5513.2661     6   feasible  1  0
 5:  1627.7798    30   feasible  1  0
 6:  1212.0214    38   feasible  2  0
 7:   982.9735    51   feasible  2  0
 8:   751.3543    88 infeasible  3  0
 9:   428.5539   163 infeasible  4  0
10:    45.2926   838 infeasible  4  0
11:     0.0000  8699 infeasible  4  0
Next = 1409.83547502989 mc.cores= 2 
       penalty peaks     status fp fn
 1:        Inf     0   feasible  0  2
 2: 17978.7661     2   feasible  1  1
 3:  8873.4393     3   feasible  1  0
 4:  5513.2661     6   feasible  1  0
 5:  1627.7798    30   feasible  1  0
 6:  1409.8355    34   feasible  1  0
 7:  1212.0214    38   feasible  2  0
 8:   982.9735    51   feasible  2  0
 9:   751.3543    88 infeasible  3  0
10:   428.5539   163 infeasible  4  0
11:    45.2926   838 infeasible  4  0
12:     0.0000  8699 infeasible  4  0
Next = 1297.39272806719 mc.cores= 2 
       penalty peaks     status fp fn
 1:        Inf     0   feasible  0  2
 2: 17978.7661     2   feasible  1  1
 3:  8873.4393     3   feasible  1  0
 4:  5513.2661     6   feasible  1  0
 5:  1627.7798    30   feasible  1  0
 6:  1409.8355    34   feasible  1  0
 7:  1297.3927    35   feasible  1  0
 8:  1212.0214    38   feasible  2  0
 9:   982.9735    51   feasible  2  0
10:   751.3543    88 infeasible  3  0
11:   428.5539   163 infeasible  4  0
12:    45.2926   838 infeasible  4  0
13:     0.0000  8699 infeasible  4  0
Next = 1278.3727003346 mc.cores= 2 
       penalty peaks     status fp fn
 1:        Inf     0   feasible  0  2
 2: 17978.7661     2   feasible  1  1
 3:  8873.4393     3   feasible  1  0
 4:  5513.2661     6   feasible  1  0
 5:  1627.7798    30   feasible  1  0
 6:  1409.8355    34   feasible  1  0
 7:  1297.3927    35   feasible  1  0
 8:  1278.3727    37   feasible  2  0
 9:  1212.0214    38   feasible  2  0
10:   982.9735    51   feasible  2  0
11:   751.3543    88 infeasible  3  0
12:   428.5539   163 infeasible  4  0
13:    45.2926   838 infeasible  4  0
14:     0.0000  8699 infeasible  4  0
Next = 1280.57623459667 mc.cores= 2 
       penalty peaks     status fp fn
 1:        Inf     0   feasible  0  2
 2: 17978.7661     2   feasible  1  1
 3:  8873.4393     3   feasible  1  0
 4:  5513.2661     6   feasible  1  0
 5:  1627.7798    30   feasible  1  0
 6:  1409.8355    34   feasible  1  0
 7:  1297.3927    35   feasible  1  0
 8:  1280.5762    35   feasible  1  0
 9:  1278.3727    37   feasible  2  0
10:  1212.0214    38   feasible  2  0
11:   982.9735    51   feasible  2  0
12:   751.3543    88 infeasible  3  0
13:   428.5539   163 infeasible  4  0
14:    45.2926   838 infeasible  4  0
15:     0.0000  8699 infeasible  4  0
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:18024675-38818835/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=18024675 -end=38818835 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:18024675-38818835/coverage.bedGraph 
Next = 0, Inf mc.cores= 2 
   penalty  peaks     status fp fn
1:     Inf      0   feasible  0  2
2:       0 124910 infeasible 19  0
Next = 36.6896720252829 mc.cores= 2 
    penalty  peaks     status fp fn
1:      Inf      0   feasible  0  2
2: 36.68967  18458 infeasible 19  0
3:  0.00000 124910 infeasible 19  0
Next = 218.769522708823 mc.cores= 2 
     penalty  peaks     status fp fn
1:       Inf      0   feasible  0  2
2: 218.76952   5395 infeasible 18  0
3:  36.68967  18458 infeasible 19  0
4:   0.00000 124910 infeasible 19  0
Next = 529.839885515383 mc.cores= 2 
     penalty  peaks     status fp fn
1:       Inf      0   feasible  0  2
2: 529.83989   1768 infeasible 18  0
3: 218.76952   5395 infeasible 18  0
4:  36.68967  18458 infeasible 19  0
5:   0.00000 124910 infeasible 19  0
Next = 917.968925872768 mc.cores= 2 
     penalty  peaks     status fp fn
1:       Inf      0   feasible  0  2
2: 917.96893    512   feasible 17  0
3: 529.83989   1768 infeasible 18  0
4: 218.76952   5395 infeasible 18  0
5:  36.68967  18458 infeasible 19  0
6:   0.00000 124910 infeasible 19  0
Next = 1490.53599572219 mc.cores= 2 
      penalty  peaks     status fp fn
1:        Inf      0   feasible  0  2
2: 1490.53600     91   feasible 11  0
3:  917.96893    512   feasible 17  0
4:  529.83989   1768 infeasible 18  0
5:  218.76952   5395 infeasible 18  0
6:   36.68967  18458 infeasible 19  0
7:    0.00000 124910 infeasible 19  0
Next = 3213.26483722086 mc.cores= 2 
      penalty  peaks     status fp fn
1:        Inf      0   feasible  0  2
2: 3213.26484     13   feasible 11  0
3: 1490.53600     91   feasible 11  0
4:  917.96893    512   feasible 17  0
5:  529.83989   1768 infeasible 18  0
6:  218.76952   5395 infeasible 18  0
7:   36.68967  18458 infeasible 19  0
8:    0.00000 124910 infeasible 19  0
Next = 11300.2803878455 mc.cores= 2 
       penalty  peaks     status fp fn
1:         Inf      0   feasible  0  2
2: 11300.28039      1   feasible  0  0
3:  3213.26484     13   feasible 11  0
4:  1490.53600     91   feasible 11  0
5:   917.96893    512   feasible 17  0
6:   529.83989   1768 infeasible 18  0
7:   218.76952   5395 infeasible 18  0
8:    36.68967  18458 infeasible 19  0
9:     0.00000 124910 infeasible 19  0
Next = 4471.0446939609 mc.cores= 2 
        penalty  peaks     status fp fn
 1:         Inf      0   feasible  0  2
 2: 11300.28039      1   feasible  0  0
 3:  4471.04469      7   feasible 16  0
 4:  3213.26484     13   feasible 11  0
 5:  1490.53600     91   feasible 11  0
 6:   917.96893    512   feasible 17  0
 7:   529.83989   1768 infeasible 18  0
 8:   218.76952   5395 infeasible 18  0
 9:    36.68967  18458 infeasible 19  0
10:     0.00000 124910 infeasible 19  0
Next = 5441.00057584523 mc.cores= 2 
        penalty  peaks     status fp fn
 1:         Inf      0   feasible  0  2
 2: 11300.28039      1   feasible  0  0
 3:  5441.00058      5   feasible 12  0
 4:  4471.04469      7   feasible 16  0
 5:  3213.26484     13   feasible 11  0
 6:  1490.53600     91   feasible 11  0
 7:   917.96893    512   feasible 17  0
 8:   529.83989   1768 infeasible 18  0
 9:   218.76952   5395 infeasible 18  0
10:    36.68967  18458 infeasible 19  0
11:     0.00000 124910 infeasible 19  0
Next = 5698.99461176057 mc.cores= 2 
        penalty  peaks     status fp fn
 1:         Inf      0   feasible  0  2
 2: 11300.28039      1   feasible  0  0
 3:  5698.99461      5   feasible 12  0
 4:  5441.00058      5   feasible 12  0
 5:  4471.04469      7   feasible 16  0
 6:  3213.26484     13   feasible 11  0
 7:  1490.53600     91   feasible 11  0
 8:   917.96893    512   feasible 17  0
 9:   529.83989   1768 infeasible 18  0
10:   218.76952   5395 infeasible 18  0
11:    36.68967  18458 infeasible 19  0
12:     0.00000 124910 infeasible 19  0
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:38868835-39154935/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=38868835 -end=39154935 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:38868835-39154935/coverage.bedGraph 
Next = 0, Inf mc.cores= 2 
   penalty peaks     status fp fn
1:     Inf     0   feasible  0  2
2:       0  7331 infeasible  4  0
Next = 59.9778972399287 mc.cores= 2 
   penalty peaks     status fp fn
1:     Inf     0   feasible  0  2
2: 59.9779   690 infeasible  4  0
3:  0.0000  7331 infeasible  4  0
Next = 578.584635245901 mc.cores= 2 
    penalty peaks     status fp fn
1:      Inf     0   feasible  0  2
2: 578.5846   117 infeasible  4  0
3:  59.9779   690 infeasible  4  0
4:   0.0000  7331 infeasible  4  0
Next = 2502.31510622647 mc.cores= 2 
     penalty peaks     status fp fn
1:       Inf     0   feasible  0  2
2: 2502.3151    13 infeasible  1  0
3:  578.5846   117 infeasible  4  0
4:   59.9779   690 infeasible  4  0
5:    0.0000  7331 infeasible  4  0
Next = 953.082940908957, 14896.1724287665 mc.cores= 2 
      penalty peaks     status fp fn
1:        Inf     0   feasible  0  2
2: 14896.1724     3   feasible  1  0
3:  2502.3151    13 infeasible  1  0
4:   953.0829    46 infeasible  4  0
5:   578.5846   117 infeasible  4  0
6:    59.9779   690 infeasible  4  0
7:     0.0000  7331 infeasible  4  0
Next = 1423.16901964826, 47181.8894911807 mc.cores= 2 
      penalty peaks     status fp fn
1:        Inf     0   feasible  0  2
2: 47181.8895     1   feasible  0  2
3: 14896.1724     3   feasible  1  0
4:  2502.3151    13 infeasible  1  0
5:  1423.1690    27 infeasible  4  0
6:   953.0829    46 infeasible  4  0
7:   578.5846   117 infeasible  4  0
8:    59.9779   690 infeasible  4  0
9:     0.0000  7331 infeasible  4  0
Next = 1842.0233113825, 34028.7002901174 mc.cores= 2 
       penalty peaks     status fp fn
 1:        Inf     0   feasible  0  2
 2: 47181.8895     1   feasible  0  2
 3: 34028.7003     2   feasible  1  1
 4: 14896.1724     3   feasible  1  0
 5:  2502.3151    13 infeasible  1  0
 6:  1842.0233    17 infeasible  3  0
 7:  1423.1690    27 infeasible  4  0
 8:   953.0829    46 infeasible  4  0
 9:   578.5846   117 infeasible  4  0
10:    59.9779   690 infeasible  4  0
11:     0.0000  7331 infeasible  4  0
Next = 2197.9862043969 mc.cores= 2 
       penalty peaks     status fp fn
 1:        Inf     0   feasible  0  2
 2: 47181.8895     1   feasible  0  2
 3: 34028.7003     2   feasible  1  1
 4: 14896.1724     3   feasible  1  0
 5:  2502.3151    13 infeasible  1  0
 6:  2197.9862    14 infeasible  2  0
 7:  1842.0233    17 infeasible  3  0
 8:  1423.1690    27 infeasible  4  0
 9:   953.0829    46 infeasible  4  0
10:   578.5846   117 infeasible  4  0
11:    59.9779   690 infeasible  4  0
12:     0.0000  7331 infeasible  4  0
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:18024675-38818835/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=18024675 -end=38818835 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:18024675-38818835/coverage.bedGraph 
Next = 0, Inf mc.cores= 2 
   penalty  peaks     status fp fn
1:     Inf      0   feasible  0 11
2:       0 188102 infeasible 19  0
Next = 81.7019482386293 mc.cores= 2 
    penalty  peaks     status fp fn
1:      Inf      0   feasible  0 11
2: 81.70195  11128 infeasible 18  0
3:  0.00000 188102 infeasible 19  0
Next = 1302.56297131783 mc.cores= 2 
      penalty  peaks     status fp fn
1:        Inf      0   feasible  0 11
2: 1302.56297    494 infeasible 15  0
3:   81.70195  11128 infeasible 18  0
4:    0.00000 188102 infeasible 19  0
Next = 22360.7910917813 mc.cores= 2 
       penalty  peaks     status fp fn
1:         Inf      0   feasible  0 11
2: 22360.79109     24   feasible  3  2
3:  1302.56297    494 infeasible 15  0
4:    81.70195  11128 infeasible 18  0
5:     0.00000 188102 infeasible 19  0
Next = 2930.10711592347, 402878.352285663 mc.cores= 2 
        penalty  peaks     status fp fn
1:          Inf      0   feasible  0 11
2: 402878.35229      8   feasible  1  4
3:  22360.79109     24   feasible  3  2
4:   2930.10712    129   feasible 12  0
5:   1302.56297    494 infeasible 15  0
6:     81.70195  11128 infeasible 18  0
7:      0.00000 188102 infeasible 19  0
Next = 6650.48848523192, 1020025.75321782 mc.cores= 2 
        penalty  peaks     status fp fn
1:          Inf      0   feasible  0 11
2: 1.020026e+06      3   feasible  1  7
3: 4.028784e+05      8   feasible  1  4
4: 2.236079e+04     24   feasible  3  2
5: 6.650488e+03     55 infeasible  9  0
6: 2.930107e+03    129   feasible 12  0
7: 1.302563e+03    494 infeasible 15  0
8: 8.170195e+01  11128 infeasible 18  0
9: 0.000000e+00 188102 infeasible 19  0
Next = 11863.3563962849, 582653.074071439 mc.cores= 2 
         penalty  peaks     status fp fn
 1:          Inf      0   feasible  0 11
 2: 1.020026e+06      3   feasible  1  7
 3: 5.826531e+05      4   feasible  1  5
 4: 4.028784e+05      8   feasible  1  4
 5: 2.236079e+04     24   feasible  3  2
 6: 1.186336e+04     36   feasible  6  2
 7: 6.650488e+03     55 infeasible  9  0
 8: 2.930107e+03    129   feasible 12  0
 9: 1.302563e+03    494 infeasible 15  0
10: 8.170195e+01  11128 infeasible 18  0
11: 0.000000e+00 188102 infeasible 19  0
Next = 17002.9028329781, 498752.472938471 mc.cores= 2 
         penalty  peaks     status fp fn
 1:          Inf      0   feasible  0 11
 2: 1.020026e+06      3   feasible  1  7
 3: 5.826531e+05      4   feasible  1  5
 4: 4.987525e+05      6   feasible  1  4
 5: 4.028784e+05      8   feasible  1  4
 6: 2.236079e+04     24   feasible  3  2
 7: 1.700290e+04     29   feasible  5  2
 8: 1.186336e+04     36   feasible  6  2
 9: 6.650488e+03     55 infeasible  9  0
10: 2.930107e+03    129   feasible 12  0
11: 1.302563e+03    494 infeasible 15  0
12: 8.170195e+01  11128 infeasible 18  0
13: 0.000000e+00 188102 infeasible 19  0
Next = 20121.9011727259, 557826.241160784 mc.cores= 2 
         penalty  peaks     status fp fn
 1:          Inf      0   feasible  0 11
 2: 1.020026e+06      3   feasible  1  7
 3: 5.826531e+05      4   feasible  1  5
 4: 5.578262e+05      5   feasible  1  4
 5: 4.987525e+05      6   feasible  1  4
 6: 4.028784e+05      8   feasible  1  4
 7: 2.236079e+04     24   feasible  3  2
 8: 2.012190e+04     27   feasible  4  2
 9: 1.700290e+04     29   feasible  5  2
10: 1.186336e+04     36   feasible  6  2
11: 6.650488e+03     55 infeasible  9  0
12: 2.930107e+03    129   feasible 12  0
13: 1.302563e+03    494 infeasible 15  0
14: 8.170195e+01  11128 infeasible 18  0
15: 0.000000e+00 188102 infeasible 19  0
Next = 21292.4748960771 mc.cores= 2 
         penalty  peaks     status fp fn
 1:          Inf      0   feasible  0 11
 2: 1.020026e+06      3   feasible  1  7
 3: 5.826531e+05      4   feasible  1  5
 4: 5.578262e+05      5   feasible  1  4
 5: 4.987525e+05      6   feasible  1  4
 6: 4.028784e+05      8   feasible  1  4
 7: 2.236079e+04     24   feasible  3  2
 8: 2.129247e+04     26   feasible  4  2
 9: 2.012190e+04     27   feasible  4  2
10: 1.700290e+04     29   feasible  5  2
11: 1.186336e+04     36   feasible  6  2
12: 6.650488e+03     55 infeasible  9  0
13: 2.930107e+03    129   feasible 12  0
14: 1.302563e+03    494 infeasible 15  0
15: 8.170195e+01  11128 infeasible 18  0
16: 0.000000e+00 188102 infeasible 19  0
Next = 21710.7179834712 mc.cores= 2 
         penalty  peaks     status fp fn
 1:          Inf      0   feasible  0 11
 2: 1.020026e+06      3   feasible  1  7
 3: 5.826531e+05      4   feasible  1  5
 4: 5.578262e+05      5   feasible  1  4
 5: 4.987525e+05      6   feasible  1  4
 6: 4.028784e+05      8   feasible  1  4
 7: 2.236079e+04     24   feasible  3  2
 8: 2.171072e+04     25   feasible  3  2
 9: 2.129247e+04     26   feasible  4  2
10: 2.012190e+04     27   feasible  4  2
11: 1.700290e+04     29   feasible  5  2
12: 1.186336e+04     36   feasible  6  2
13: 6.650488e+03     55 infeasible  9  0
14: 2.930107e+03    129   feasible 12  0
15: 1.302563e+03    494 infeasible 15  0
16: 8.170195e+01  11128 infeasible 18  0
17: 0.000000e+00 188102 infeasible 19  0
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:38868835-39154935/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=38868835 -end=39154935 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:38868835-39154935/coverage.bedGraph 
Next = 0, Inf mc.cores= 2 
   penalty peaks     status fp fn
1:     Inf     0   feasible  0  2
2:       0  1642 infeasible  4  0
Next = 139.437603605681 mc.cores= 2 
    penalty peaks     status fp fn
1:      Inf     0   feasible  0  2
2: 139.4376   379 infeasible  3  0
3:   0.0000  1642 infeasible  4  0
Next = 548.675471337989 mc.cores= 2 
    penalty peaks     status fp fn
1:      Inf     0   feasible  0  2
2: 548.6755   116   feasible  2  1
3: 139.4376   379 infeasible  3  0
4:   0.0000  1642 infeasible  4  0
Next = 1142.04357920082 mc.cores= 2 
     penalty peaks     status fp fn
1:       Inf     0   feasible  0  2
2: 1142.0436    27   feasible  1  0
3:  548.6755   116   feasible  2  1
4:  139.4376   379 infeasible  3  0
5:    0.0000  1642 infeasible  4  0
Next = 756.736794519444, 2412.12890648386 mc.cores= 2 
     penalty peaks     status fp fn
1:       Inf     0   feasible  0  2
2: 2412.1289     6   feasible  1  2
3: 1142.0436    27   feasible  1  0
4:  756.7368    61   feasible  2  0
5:  548.6755   116   feasible  2  1
6:  139.4376   379 infeasible  3  0
7:    0.0000  1642 infeasible  4  0
Next = 920.926996995679, 1646.46319724248 mc.cores= 2 
     penalty peaks     status fp fn
1:       Inf     0   feasible  0  2
2: 2412.1289     6   feasible  1  2
3: 1646.4632    13   feasible  1  0
4: 1142.0436    27   feasible  1  0
5:  920.9270    41   feasible  2  0
6:  756.7368    61   feasible  2  0
7:  548.6755   116   feasible  2  1
8:  139.4376   379 infeasible  3  0
9:    0.0000  1642 infeasible  4  0
Next = 1035.08827518956, 2125.25656055431 mc.cores= 2 
      penalty peaks     status fp fn
 1:       Inf     0   feasible  0  2
 2: 2412.1289     6   feasible  1  2
 3: 2125.2566    10   feasible  1  2
 4: 1646.4632    13   feasible  1  0
 5: 1142.0436    27   feasible  1  0
 6: 1035.0883    35   feasible  2  0
 7:  920.9270    41   feasible  2  0
 8:  756.7368    61   feasible  2  0
 9:  548.6755   116   feasible  2  1
10:  139.4376   379 infeasible  3  0
11:    0.0000  1642 infeasible  4  0
Next = 1066.20538554032, 1938.77441539598 mc.cores= 2 
      penalty peaks     status fp fn
 1:       Inf     0   feasible  0  2
 2: 2412.1289     6   feasible  1  2
 3: 2125.2566    10   feasible  1  2
 4: 1938.7744    12   feasible  1  0
 5: 1646.4632    13   feasible  1  0
 6: 1142.0436    27   feasible  1  0
 7: 1066.2054    33   feasible  1  0
 8: 1035.0883    35   feasible  2  0
 9:  920.9270    41   feasible  2  0
10:  756.7368    61   feasible  2  0
11:  548.6755   116   feasible  2  1
12:  139.4376   379 infeasible  3  0
13:    0.0000  1642 infeasible  4  0
Next = 1050.48185185532, 2037.77064927318 mc.cores= 2 
      penalty peaks     status fp fn
 1:       Inf     0   feasible  0  2
 2: 2412.1289     6   feasible  1  2
 3: 2125.2566    10   feasible  1  2
 4: 2037.7706    11   feasible  1  0
 5: 1938.7744    12   feasible  1  0
 6: 1646.4632    13   feasible  1  0
 7: 1142.0436    27   feasible  1  0
 8: 1066.2054    33   feasible  1  0
 9: 1050.4819    34   feasible  2  0
10: 1035.0883    35   feasible  2  0
11:  920.9270    41   feasible  2  0
12:  756.7368    61   feasible  2  0
13:  548.6755   116   feasible  2  1
14:  139.4376   379 infeasible  3  0
15:    0.0000  1642 infeasible  4  0
Searching for /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/*/target.tsv files for training.
Found 8 target.tsv files for training.
Learned regularization parameter and weights:
                          0
(Intercept)       1.7346107
log.quartile.100% 0.2173258
log.data          0.6093460
Train errors:
    status targets
1: correct       8
Writing model to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/model.RData 
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:125919472-128616069/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:125919472-128616069/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:125919472-128616069/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=125919472 -end=128616069 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:125919472-128616069/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=125919472 -end=128616069 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:125919472-128616069/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:125919472-128616069/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:125919472-128616069 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:125919472-128616069/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:125919472-128616069 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:125919472-128616069/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:125919472-128616069/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=125919472 -end=128616069 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:125919472-128616069/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=125919472 -end=128616069 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:125919472-128616069/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:125919472-128616069/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:125919472-128616069 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:125919472-128616069/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:125919472-128616069 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:125919472-128616069/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:125919472-128616069/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=125919472 -end=128616069 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:125919472-128616069/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=125919472 -end=128616069 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:125919472-128616069/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:125919472-128616069/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:125919472-128616069 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:125919472-128616069/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:125919472-128616069 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:125919472-128616069/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:125919472-128616069/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=125919472 -end=128616069 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:125919472-128616069/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:125919472-128616069/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:125919472-128616069 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=125919472 -end=128616069 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:125919472-128616069/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:125919472-128616069/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:125919472-128616069 so not predicting peaks.
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

[[5]]
NULL

[[6]]
NULL

[[7]]
NULL

[[8]]
NULL

Found 0 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:125919472-128616069/peaks.bed files.
No predicted peaks.
No labels.
No joint problems.
list()
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:18024675-38818835/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=18024675 -end=38818835 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:18024675-38818835/coverage.bedGraph 
Predicting penalty=47531.3942495512 log(penalty)=10.7691457032732 based on 2 features.
Computed /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:18024675-38818835/features.tsv
Predicting penalty=25569.0326953035 log(penalty)=10.1491372378983 based on 2 features.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:18024675-38818835/peaks.bed with 13 peaks.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:18024675-38818835/peaks.bed with 6 peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:18024675-38818835/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=18024675 -end=38818835 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:18024675-38818835/coverage.bedGraph 
Predicting penalty=31158.2403591386 log(penalty)=10.3468340272457 based on 2 features.
Computed /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:18024675-38818835/features.tsv
Predicting penalty=24102.5486810884 log(penalty)=10.0900728682892 based on 2 features.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:18024675-38818835/peaks.bed with 1 peak.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:18024675-38818835/peaks.bed with 1 peak.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:18024675-38818835/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=18024675 -end=38818835 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:18024675-38818835/coverage.bedGraph 
Predicting penalty=26067.5153341588 log(penalty)=10.1684451949117 based on 2 features.
Computed /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:18024675-38818835/features.tsv
Predicting penalty=23657.8493126236 log(penalty)=10.0714502336807 based on 2 features.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:18024675-38818835/peaks.bed with 1 peak.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:18024675-38818835/peaks.bed with 1 peak.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:18024675-38818835/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=18024675 -end=38818835 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:18024675-38818835/coverage.bedGraph 
Predicting penalty=37864.9564289761 log(penalty)=10.5417813308534 based on 2 features.
Computed /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:18024675-38818835/features.tsv
Predicting penalty=34390.5892014669 log(penalty)=10.4455382362097 based on 2 features.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:18024675-38818835/peaks.bed with 13 peaks.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:18024675-38818835/peaks.bed with 15 peaks.
[[1]]
    chrom chromStart chromEnd status     mean
 1: chr10   38815701 38818627   peak 20.15210
 2: chr10   38696128 38737794   peak  7.21488
 3: chr10   38647357 38670314   peak 10.53540
 4: chr10   38384625 38408118   peak 12.76170
 5: chr10   38301382 38353868   peak 12.98040
 6: chr10   38238016 38260604   peak  9.90694
 7: chr10   38114426 38144261   peak 10.63730
 8: chr10   38047997 38104665   peak  3.76512
 9: chr10   35817878 35866006   peak  7.63709
10: chr10   35603124 35621744   peak  7.42589
11: chr10   35289052 35372991   peak  9.57203
12: chr10   33376953 33399109   peak  3.46452
13: chr10   33185441 33225443   peak  8.90205

[[2]]
   chrom chromStart chromEnd status     mean
1: chr10   38815694 38818585   peak 35.54760
2: chr10   38645956 38737506   peak  8.40671
3: chr10   38114182 38145279   peak  9.68081
4: chr10   35776112 35866723   peak  9.93613
5: chr10   35289261 35378331   peak 10.59540
6: chr10   33183426 33225787   peak 11.22770

[[3]]
   chrom chromStart chromEnd status    mean
1: chr10   38815721 38818660   peak 28.5308

[[4]]
   chrom chromStart chromEnd status    mean
1: chr10   38815704 38818572   peak 29.5429

[[5]]
   chrom chromStart chromEnd status    mean
1: chr10   38815714 38818661   peak 30.6339

[[6]]
   chrom chromStart chromEnd status    mean
1: chr10   38815716 38818612   peak 23.7683

[[7]]
    chrom chromStart chromEnd status     mean
 1: chr10   38696463 38738037   peak 13.29800
 2: chr10   38646816 38668245   peak 20.10430
 3: chr10   38384338 38407883   peak 13.39380
 4: chr10   38300958 38354116   peak 17.64790
 5: chr10   38233526 38263507   peak 14.23380
 6: chr10   38113867 38144904   peak 14.20400
 7: chr10   38038457 38101280   peak  4.00648
 8: chr10   35772403 35865873   peak 13.31870
 9: chr10   35603838 35623355   peak 10.40070
10: chr10   35418163 35503120   peak  7.93467
11: chr10   35292976 35378177   peak 16.32260
12: chr10   35083549 35097570   peak  6.80522
13: chr10   33599314 33619573   peak 16.28460
14: chr10   33465654 33560124   peak 19.02650
15: chr10   33183577 33225826   peak 20.08110

[[8]]
    chrom chromStart chromEnd status     mean
 1: chr10   38815703 38818659   peak 20.09370
 2: chr10   38694918 38737981   peak 11.81870
 3: chr10   38646970 38668127   peak 10.34660
 4: chr10   38384573 38407368   peak  9.22360
 5: chr10   38301598 38354435   peak 11.33370
 6: chr10   38229439 38261999   peak  9.79647
 7: chr10   38114319 38144938   peak  9.60253
 8: chr10   38045591 38106190   peak  4.89044
 9: chr10   35772711 35865523   peak  8.95578
10: chr10   35603670 35623896   peak  7.91254
11: chr10   35428710 35504531   peak  6.71368
12: chr10   35284298 35377824   peak 10.54730
13: chr10   33183244 33229848   peak 10.36070

Found 8 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:18024675-38818835/peaks.bed files.
51 total peaks form 17 overlapping peak clusters.
Found 7 labeled regions with no peaks out of 19 total.
Creating 24 joint segmentation problems for chr10:18024675-38818835
   1 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33061897-33156338
   2 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33156338-33268111
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33061897-33156338/segmentations.RData 
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33156338-33268111/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
5           -Inf       3.782523     5      2
4       3.782523       4.438434     4      2
3       4.438434       6.062042     3      1
2       6.062042       8.304005     2      1
1       8.304005       9.194084     1      1
0       9.194084            Inf     0      0
Writing target interval (9.19408425014987, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33061897-33156338/target.tsv
Train error:
  min.log.lambda max.log.lambda peaks errors
7           -Inf       5.517358     7      0
6       5.517358       6.191127     6      0
5       6.191127       7.047323     5      0
4       7.047323      10.446341     4      0
3      10.446341      11.151351     3      0
2      11.151351      11.277186     2      0
1      11.277186      12.471972     1      0
0      12.471972            Inf     0      0
Writing target interval (-Inf, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33156338-33268111/target.tsv
   3 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33432381-33579719
   4 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33579719-33639832
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33579719-33639832/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
7           -Inf       0.133693     7      3
6       0.133693       6.406002     6      3
5       6.406002       6.832590     5      2
4       6.832590       7.452168     4      1
3       7.452168       8.501688     3      1
2       8.501688      10.068039     2      0
1      10.068039      11.418431     1      0
0      11.418431            Inf     0      1
Writing target interval (8.50168837017234, 11.4184307470904) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33579719-33639832/target.tsv
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33432381-33579719/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
4           -Inf       5.310898     4      1
3       5.310898       9.028102     3      1
2       9.028102      11.237450     2      0
1      11.237450      12.523475     1      0
0      12.523475            Inf     0      1
Writing target interval (9.02810249181461, 12.5234745238434) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33432381-33579719/target.tsv
   5 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33692954-33974944
   6 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35182819-35261002
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35182819-35261002/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
5           -Inf       4.932972     5      2
4       4.932972       7.024442     4      1
2       7.024442       7.186099     2      1
1       7.186099       7.860794     1      1
0       7.860794            Inf     0      0
Writing target interval (7.86079427156589, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35182819-35261002/target.tsv
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33692954-33974944/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
2           -Inf       6.679695     2      0
1       6.679695       8.810370     1      0
0       8.810370            Inf     0      0
Writing target interval (-Inf, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33692954-33974944/target.tsv
   8 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:37986517-38109457
   7 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35262048-35400718
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:37986517-38109457/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
6           -Inf       7.408831     6      2
5       7.408831       7.859507     5      2
4       7.859507       8.144973     4      2
3       8.144973      10.318205     3      1
1      10.318205      10.944952     1      1
0      10.944952            Inf     0      0
Writing target interval (10.9449519813094, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:37986517-38109457/target.tsv
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35262048-35400718/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
8           -Inf       7.124053     8      4
7       7.124053       7.999759     7      2
6       7.999759       8.047407     6      2
5       8.047407       8.112719     5      2
4       8.112719      10.892641     4      0
3      10.892641      11.562525     3      2
2      11.562525      11.799762     2      2
1      11.799762      12.735753     1      2
0      12.735753            Inf     0      4
Writing target interval (8.11271898832127, 10.8926409488751) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35262048-35400718/target.tsv
   9 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38281690-38369344
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38281690-38369344/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
8           -Inf       5.048446     8      2
7       5.048446       7.218776     7      1
6       7.218776       7.506473     6      1
5       7.506473       7.833705     5      0
4       7.833705      10.961291     4      0
3      10.961291      11.471097     3      1
2      11.471097      11.942367     2      1
1      11.942367      12.545944     1      1
0      12.545944            Inf     0      2
Writing target interval (7.50647279847433, 10.9612907400795) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38281690-38369344/target.tsv
  10 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38369344-38415654
  11 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38415654-38444134
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38415654-38444134/segmentations.RData 
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38369344-38415654/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
7           -Inf       5.444646     7      3
4       5.444646       6.129660     4      2
3       6.129660       7.331758     3      2
2       7.331758       9.019223     2      1
1       9.019223       9.627583     1      1
0       9.627583            Inf     0      0
Writing target interval (9.62758259956084, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38415654-38444134/target.tsv
Train error:
  min.log.lambda max.log.lambda peaks errors
7           -Inf       4.539851     7      4
6       4.539851       6.513245     6      2
5       6.513245       6.932850     5      2
4       6.932850       9.610148     4      0
3       9.610148      10.391219     3      2
2      10.391219      11.303478     2      2
1      11.303478      11.490260     1      2
0      11.490260            Inf     0      4
Writing target interval (6.93285016948119, 9.6101481205969) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38369344-38415654/target.tsv
  12 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38585584-38635440
  13 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38635440-38682703
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38585584-38635440/segmentations.RData 
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38635440-38682703/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
7           -Inf       4.896200     7      3
6       4.896200       5.434658     6      3
5       5.434658       6.135185     5      3
2       6.135185       7.061554     2      2
1       7.061554       7.346144     1      1
0       7.346144            Inf     0      0
Writing target interval (7.34614413584966, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38585584-38635440/target.tsv
Train error:
  min.log.lambda max.log.lambda peaks errors
5           -Inf        5.97398     5      0
4        5.97398       10.16508     4      0
3       10.16508       10.36309     3      1
2       10.36309       10.90814     2      1
1       10.90814       11.69606     1      1
0       11.69606            Inf     0      2
Writing target interval (-Inf, 10.1650761298018) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38635440-38682703/target.tsv
  15 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38751087-38790664
  14 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38682703-38751087
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38751087-38790664/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
5           -Inf       4.988485     5      2
4       4.988485       6.451697     4      2
2       6.451697       6.820540     2      2
1       6.820540       7.987252     1      1
0       7.987252            Inf     0      0
Writing target interval (7.98725193184334, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38751087-38790664/target.tsv
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38682703-38751087/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
4           -Inf       10.27995     4      0
3       10.27995       10.47496     3      1
2       10.47496       11.07761     2      1
1       11.07761       11.44213     1      1
0       11.44213            Inf     0      2
Writing target interval (-Inf, 10.2799533627815) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38682703-38751087/target.tsv
  16 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38807475-38814164
  17 /   17 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38814164-38818835
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38814164-38818835/segmentations.RData 
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38807475-38814164/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
8           -Inf       8.155013     8      0
7       8.155013       9.607825     7      2
6       9.607825       9.642664     6      2
5       9.642664       9.810065     5      2
4       9.810065       9.886119     4      4
3       9.886119       9.891666     3      6
2       9.891666      10.152900     2      6
1      10.152900      10.194222     1      6
0      10.194222            Inf     0      8
Writing target interval (-Inf, 8.15501336754122) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38814164-38818835/target.tsv
Train error:
  min.log.lambda max.log.lambda peaks errors
7           -Inf       1.928636     7      3
6       1.928636       4.779439     6      3
3       4.779439       5.201231     3      2
2       5.201231       6.225349     2      1
1       6.225349       6.977714     1      0
0       6.977714            Inf     0      0
Writing target interval (6.2253491216589, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38807475-38814164/target.tsv
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

[[5]]
NULL

[[6]]
NULL

[[7]]
NULL

[[8]]
NULL

[[9]]
NULL

[[10]]
NULL

[[11]]
NULL

[[12]]
NULL

[[13]]
NULL

[[14]]
NULL

[[15]]
NULL

[[16]]
NULL

[[17]]
NULL

bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:38868835-39154935/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=38868835 -end=39154935 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:38868835-39154935/coverage.bedGraph 
Predicting penalty=7665.41298633812 log(penalty)=8.94447366935063 based on 2 features.
Computed /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:38868835-39154935/features.tsv
Predicting penalty=3686.0458606275 log(penalty)=8.2123095799938 based on 2 features.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:38868835-39154935/peaks.bed with 2 peaks.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:38868835-39154935/peaks.bed with 2 peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:38868835-39154935/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=38868835 -end=39154935 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:38868835-39154935/coverage.bedGraph 
Predicting penalty=6122.83901475193 log(penalty)=8.7197811592414 based on 2 features.
Computed /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:38868835-39154935/features.tsv
Predicting penalty=5450.79244903421 log(penalty)=8.60351628057974 based on 2 features.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:38868835-39154935/peaks.bed with 4 peaks.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:38868835-39154935/peaks.bed with 4 peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:38868835-39154935/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=38868835 -end=39154935 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:38868835-39154935/coverage.bedGraph 
Predicting penalty=6489.08540415655 log(penalty)=8.77787687590866 based on 2 features.
Computed /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:38868835-39154935/features.tsv
Predicting penalty=4671.06570190933 log(penalty)=8.44914252632254 based on 2 features.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:38868835-39154935/peaks.bed with 4 peaks.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:38868835-39154935/peaks.bed with 2 peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:38868835-39154935/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=38868835 -end=39154935 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:38868835-39154935/coverage.bedGraph 
Predicting penalty=1456.03967706727 log(penalty)=7.28347547911835 based on 2 features.
Computed /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:38868835-39154935/features.tsv
Predicting penalty=3983.34258801144 log(penalty)=8.289876592039 based on 2 features.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:38868835-39154935/peaks.bed with 7 peaks.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:38868835-39154935/peaks.bed with 1 peak.
[[1]]
   chrom chromStart chromEnd status    mean
1: chr10   39037948 39049209   peak 2.76219
2: chr10   38944932 38983589   peak 2.84908

[[2]]
   chrom chromStart chromEnd status    mean
1: chr10   39133682 39141000   peak 5.30186
2: chr10   39036965 39044162   peak 5.92386

[[3]]
   chrom chromStart chromEnd status    mean
1: chr10   39126990 39141000   peak 3.88173
2: chr10   39036267 39043641   peak 5.97939
3: chr10   38901598 39004643   peak 4.02578
4: chr10   38877032 38893297   peak 4.74934

[[4]]
   chrom chromStart chromEnd status    mean
1: chr10   39133954 39141000   peak 3.50199
2: chr10   39036163 39044097   peak 5.79947
3: chr10   38904333 39004664   peak 4.12250
4: chr10   38872335 38893396   peak 4.97740

[[5]]
   chrom chromStart chromEnd status    mean
1: chr10   39127760 39141000   peak 3.38965
2: chr10   39036112 39102725   peak 3.39375
3: chr10   38899495 38988007   peak 3.34016
4: chr10   38869740 38893377   peak 4.14786

[[6]]
   chrom chromStart chromEnd status    mean
1: chr10   39138134 39141000   peak 5.18807
2: chr10   38907466 38997309   peak 3.64535

[[7]]
   chrom chromStart chromEnd status     mean
1: chr10   39134690 39139892   peak 0.832372
2: chr10   39047782 39049556   peak 2.727170
3: chr10   39015801 39017326   peak 2.686560
4: chr10   38970306 38975239   peak 1.129740
5: chr10   38948037 38950222   peak 2.208240
6: chr10   38944096 38946448   peak 1.181550
7: chr10   38939123 38942903   peak 1.585190

[[8]]
   chrom chromStart chromEnd status    mean
1: chr10   39131797 39141000   peak 2.75628

Found 8 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:38868835-39154935/peaks.bed files.
26 total peaks form 6 overlapping peak clusters.
Found 3 labeled regions with no peaks out of 4 total.
Creating 9 joint segmentation problems for chr10:38868835-39154935
   1 /    4 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39098319-39111384
   2 /    4 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125132-39125552
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125132-39125552/segmentations.RData 
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39098319-39111384/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
3           -Inf       6.294826     3      2
2       6.294826       7.637556     2      3
0       7.637556            Inf     0      4
Writing target interval (-Inf, 6.29482574979588) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125132-39125552/target.tsv
Train error:
  min.log.lambda max.log.lambda peaks errors
5           -Inf       5.241559     5      2
4       5.241559       5.339684     4      2
2       5.339684       7.519056     2      2
1       7.519056       8.054002     1      1
0       8.054002            Inf     0      0
Writing target interval (8.05400173034491, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39098319-39111384/target.tsv
   3 /    4 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125615-39126266
   4 /    4 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39129862-39148318
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125615-39126266/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
2           -Inf       5.998208     2      0
1       5.998208       7.496773     1      0
0       7.496773            Inf     0      0
Writing target interval (-Inf, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125615-39126266/target.tsv
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39129862-39148318/segmentations.RData 
Train error:
  min.log.lambda max.log.lambda peaks errors
6           -Inf       5.770721     6      3
5       5.770721       6.006962     5      2
4       6.006962       6.609556     4      2
3       6.609556       7.078107     3      2
2       7.078107       7.492843     2      1
1       7.492843       7.926250     1      1
0       7.926250            Inf     0      0
Writing target interval (7.92625043011064, Inf) to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39129862-39148318/target.tsv
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:42746000-46426964/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:42746000-46426964/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:42746000-46426964/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=42746000 -end=46426964 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:42746000-46426964/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:42746000-46426964/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:42746000-46426964 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=42746000 -end=46426964 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:42746000-46426964/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:42746000-46426964/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:42746000-46426964 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:42746000-46426964/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:42746000-46426964/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=42746000 -end=46426964 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:42746000-46426964/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:42746000-46426964/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:42746000-46426964 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=42746000 -end=46426964 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:42746000-46426964/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:42746000-46426964/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:42746000-46426964 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:42746000-46426964/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=42746000 -end=46426964 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:42746000-46426964/coverage.bedGraphtail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:42746000-46426964/coverage.bedGraph’ for reading: No such file or directory
 
bigWigToBedGraph -chrom=chr10 -start=42746000 -end=46426964 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:42746000-46426964/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:42746000-46426964/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:42746000-46426964 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:42746000-46426964/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:42746000-46426964 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:42746000-46426964/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:42746000-46426964/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=42746000 -end=46426964 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:42746000-46426964/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=42746000 -end=46426964 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:42746000-46426964/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:42746000-46426964/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:42746000-46426964 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:42746000-46426964/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:42746000-46426964 so not predicting peaks.
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

[[5]]
NULL

[[6]]
NULL

[[7]]
NULL

[[8]]
NULL

Found 0 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:42746000-46426964/peaks.bed files.
No predicted peaks.
No labels.
No joint problems.
list()
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:47529169-47792476/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:47529169-47792476/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:47529169-47792476/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=47529169 -end=47792476 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:47529169-47792476/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:47529169-47792476/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:47529169-47792476 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=47529169 -end=47792476 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:47529169-47792476/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:47529169-47792476/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:47529169-47792476 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:47529169-47792476/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:47529169-47792476/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=47529169 -end=47792476 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:47529169-47792476/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=47529169 -end=47792476 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:47529169-47792476/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:47529169-47792476/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:47529169-47792476 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:47529169-47792476/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:47529169-47792476 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:47529169-47792476/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:47529169-47792476/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=47529169 -end=47792476 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:47529169-47792476/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=47529169 -end=47792476 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:47529169-47792476/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:47529169-47792476/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:47529169-47792476 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:47529169-47792476/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:47529169-47792476 so not predicting peaks.
tail: tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:47529169-47792476/coverage.bedGraph’ for reading: No such file or directory
cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:47529169-47792476/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=47529169 -end=47792476 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:47529169-47792476/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=47529169 -end=47792476 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:47529169-47792476/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:47529169-47792476/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:47529169-47792476 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:47529169-47792476/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:47529169-47792476 so not predicting peaks.
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

[[5]]
NULL

[[6]]
NULL

[[7]]
NULL

[[8]]
NULL

Found 0 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:47529169-47792476/peaks.bed files.
No predicted peaks.
No labels.
No joint problems.
list()
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:47892476-48055707/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:47892476-48055707/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=47892476 -end=48055707 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:47892476-48055707/coverage.bedGraph 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:47892476-48055707/coverage.bedGraph’ for reading: No such file or directory
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:47892476-48055707/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:47892476-48055707 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=47892476 -end=48055707 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:47892476-48055707/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:47892476-48055707/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:47892476-48055707 so not predicting peaks.
tail: tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:47892476-48055707/coverage.bedGraph’ for reading: No such file or directory
cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:47892476-48055707/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=47892476 -end=48055707 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:47892476-48055707/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=47892476 -end=48055707 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:47892476-48055707/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:47892476-48055707/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:47892476-48055707 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:47892476-48055707/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:47892476-48055707 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:47892476-48055707/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:47892476-48055707/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=47892476 -end=48055707 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:47892476-48055707/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:47892476-48055707/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:47892476-48055707 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=47892476 -end=48055707 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:47892476-48055707/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:47892476-48055707/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:47892476-48055707 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:47892476-48055707/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:47892476-48055707/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=47892476 -end=48055707 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:47892476-48055707/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:47892476-48055707/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:47892476-48055707 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=47892476 -end=48055707 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:47892476-48055707/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:47892476-48055707/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:47892476-48055707 so not predicting peaks.
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

[[5]]
NULL

[[6]]
NULL

[[7]]
NULL

[[8]]
NULL

Found 0 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:47892476-48055707/peaks.bed files.
No predicted peaks.
No labels.
No joint problems.
list()
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:48105707-49095536/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:48105707-49095536/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:48105707-49095536/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=48105707 -end=49095536 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:48105707-49095536/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=48105707 -end=49095536 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:48105707-49095536/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:48105707-49095536/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:48105707-49095536 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:48105707-49095536/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:48105707-49095536 so not predicting peaks.
tail: tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:48105707-49095536/coverage.bedGraph’ for reading: No such file or directory
cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:48105707-49095536/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=48105707 -end=49095536 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:48105707-49095536/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=48105707 -end=49095536 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:48105707-49095536/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:48105707-49095536/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:48105707-49095536 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:48105707-49095536/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:48105707-49095536 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:48105707-49095536/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:48105707-49095536/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=48105707 -end=49095536 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:48105707-49095536/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=48105707 -end=49095536 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:48105707-49095536/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:48105707-49095536/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:48105707-49095536 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:48105707-49095536/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:48105707-49095536 so not predicting peaks.
tail: tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:48105707-49095536/coverage.bedGraph’ for reading: No such file or directory
cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:48105707-49095536/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=48105707 -end=49095536 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:48105707-49095536/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=48105707 -end=49095536 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:48105707-49095536/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:48105707-49095536/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:48105707-49095536 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:48105707-49095536/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:48105707-49095536 so not predicting peaks.
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

[[5]]
NULL

[[6]]
NULL

[[7]]
NULL

[[8]]
NULL

Found 0 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:48105707-49095536/peaks.bed files.
No predicted peaks.
No labels.
No joint problems.
list()
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:49195536-51137410/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:49195536-51137410/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:49195536-51137410/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=49195536 -end=51137410 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:49195536-51137410/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:49195536-51137410/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:49195536-51137410 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=49195536 -end=51137410 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:49195536-51137410/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:49195536-51137410/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:49195536-51137410 so not predicting peaks.
tail: tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:49195536-51137410/coverage.bedGraph’ for reading: No such file or directory
cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:49195536-51137410/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=49195536 -end=51137410 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:49195536-51137410/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:49195536-51137410/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:49195536-51137410 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=49195536 -end=51137410 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:49195536-51137410/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:49195536-51137410/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:49195536-51137410 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:49195536-51137410/coverage.bedGraph’ for readingtail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:49195536-51137410/coverage.bedGraph’ for reading: No such file or directory
: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=49195536 -end=51137410 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:49195536-51137410/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:49195536-51137410/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:49195536-51137410 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=49195536 -end=51137410 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:49195536-51137410/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:49195536-51137410/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:49195536-51137410 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:49195536-51137410/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:49195536-51137410/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=49195536 -end=51137410 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:49195536-51137410/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:49195536-51137410/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:49195536-51137410 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=49195536 -end=51137410 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:49195536-51137410/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:49195536-51137410/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:49195536-51137410 so not predicting peaks.
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

[[5]]
NULL

[[6]]
NULL

[[7]]
NULL

[[8]]
NULL

Found 0 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:49195536-51137410/peaks.bed files.
No predicted peaks.
No labels.
No joint problems.
list()
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:51187410-51398845/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:51187410-51398845/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:51187410-51398845/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=51187410 -end=51398845 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:51187410-51398845/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:51187410-51398845/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:51187410-51398845 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=51187410 -end=51398845 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:51187410-51398845/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:51187410-51398845/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:51187410-51398845 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:51187410-51398845/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:51187410-51398845/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=51187410 -end=51398845 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:51187410-51398845/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:51187410-51398845/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:51187410-51398845 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=51187410 -end=51398845 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:51187410-51398845/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:51187410-51398845/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:51187410-51398845 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:51187410-51398845/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:51187410-51398845/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=51187410 -end=51398845 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:51187410-51398845/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:51187410-51398845/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:51187410-51398845 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=51187410 -end=51398845 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:51187410-51398845/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:51187410-51398845/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:51187410-51398845 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:51187410-51398845/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:51187410-51398845/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=51187410 -end=51398845 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:51187410-51398845/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=51187410 -end=51398845 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:51187410-51398845/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:51187410-51398845/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:51187410-51398845 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:51187410-51398845/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:51187410-51398845 so not predicting peaks.
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

[[5]]
NULL

[[6]]
NULL

[[7]]
NULL

[[8]]
NULL

Found 0 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:51187410-51398845/peaks.bed files.
No predicted peaks.
No labels.
No joint problems.
list()
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:51448845-125869472/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:51448845-125869472/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:51448845-125869472/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=51448845 -end=125869472 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:51448845-125869472/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:51448845-125869472/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:51448845-125869472 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=51448845 -end=125869472 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:51448845-125869472/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:51448845-125869472/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:51448845-125869472 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:51448845-125869472/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:51448845-125869472/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=51448845 -end=125869472 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:51448845-125869472/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=51448845 -end=125869472 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:51448845-125869472/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:51448845-125869472/coverage.bedGraph
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:51448845-125869472/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:51448845-125869472 so not predicting peaks.
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:51448845-125869472 so not predicting peaks.
tail: tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:51448845-125869472/coverage.bedGraph’ for reading: No such file or directory
cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:51448845-125869472/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=51448845 -end=125869472 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:51448845-125869472/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=51448845 -end=125869472 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:51448845-125869472/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:51448845-125869472/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:51448845-125869472 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:51448845-125869472/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:51448845-125869472 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:51448845-125869472/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:51448845-125869472/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=51448845 -end=125869472 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:51448845-125869472/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:51448845-125869472/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:51448845-125869472 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=51448845 -end=125869472 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:51448845-125869472/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:51448845-125869472/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:51448845-125869472 so not predicting peaks.
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

[[5]]
NULL

[[6]]
NULL

[[7]]
NULL

[[8]]
NULL

Found 0 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:51448845-125869472/peaks.bed files.
No predicted peaks.
No labels.
No joint problems.
list()
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:60000-17974675/jointProblems.bed.sh 
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:60000-17974675/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:60000-17974675/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=60000 -end=17974675 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:60000-17974675/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:60000-17974675/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell_/MS010302/problems/chr10:60000-17974675 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=60000 -end=17974675 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:60000-17974675/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:60000-17974675/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/bcell/MS026601/problems/chr10:60000-17974675 so not predicting peaks.
tail: tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:60000-17974675/coverage.bedGraph’ for reading: No such file or directory
cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:60000-17974675/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=60000 -end=17974675 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:60000-17974675/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=60000 -end=17974675 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:60000-17974675/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:60000-17974675/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS002201/problems/chr10:60000-17974675 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:60000-17974675/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS002202/problems/chr10:60000-17974675 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:60000-17974675/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:60000-17974675/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=60000 -end=17974675 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:60000-17974675/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:60000-17974675/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input/MS026601/problems/chr10:60000-17974675 so not predicting peaks.
bigWigToBedGraph -chrom=chr10 -start=60000 -end=17974675 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:60000-17974675/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:60000-17974675/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/Input_/MS010302/problems/chr10:60000-17974675 so not predicting peaks.
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:60000-17974675/coverage.bedGraph’ for reading: No such file or directory
tail: cannot open ‘/tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:60000-17974675/coverage.bedGraph’ for reading: No such file or directory
bigWigToBedGraph -chrom=chr10 -start=60000 -end=17974675 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:60000-17974675/coverage.bedGraph 
bigWigToBedGraph -chrom=chr10 -start=60000 -end=17974675 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/coverage.bigWig /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:60000-17974675/coverage.bedGraph 
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:60000-17974675/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney/MS002201/problems/chr10:60000-17974675 so not predicting peaks.
Error in fread(prob.cov.bedGraph) : 
  File is empty: /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:60000-17974675/coverage.bedGraph
Could not compute coverage in /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/kidney_/MS002202/problems/chr10:60000-17974675 so not predicting peaks.
[[1]]
NULL

[[2]]
NULL

[[3]]
NULL

[[4]]
NULL

[[5]]
NULL

[[6]]
NULL

[[7]]
NULL

[[8]]
NULL

Found 0 /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/samples/*/*/problems/chr10:60000-17974675/peaks.bed files.
No predicted peaks.
No labels.
No joint problems.
list()
   1 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33061897-33156338
Skipping since target.tsv exists.
   2 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33156338-33268111
Skipping since target.tsv exists.
   3 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33432381-33579719
   4 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33579719-33639832
Skipping since target.tsv exists.
Skipping since target.tsv exists.
   5 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33692954-33974944
   6 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35182819-35261002
Skipping since target.tsv exists.
Skipping since target.tsv exists.
   7 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35262048-35400718
Skipping since target.tsv exists.
   8 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:37986517-38109457
Skipping since target.tsv exists.
  10 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38369344-38415654
Skipping since target.tsv exists.
   9 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38281690-38369344
Skipping since target.tsv exists.
  11 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38415654-38444134
Skipping since target.tsv exists.
  12 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38585584-38635440
  13 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38635440-38682703
Skipping since target.tsv exists.
Skipping since target.tsv exists.
  14 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38682703-38751087
  15 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38751087-38790664
Skipping since target.tsv exists.
Skipping since target.tsv exists.
  16 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38807475-38814164
  17 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38814164-38818835
Skipping since target.tsv exists.
Skipping since target.tsv exists.
  18 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39098319-39111384
  19 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125132-39125552
Skipping since target.tsv exists.
Skipping since target.tsv exists.
  20 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125615-39126266
Skipping since target.tsv exists.
  21 /   21 labeled joint problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39129862-39148318
Skipping since target.tsv exists.
Found 21 target.tsv files for training.
Training using 18 finite targets.
Loading required namespace: future
Loading required namespace: directlabels
Train errors:
    status targets
1: correct      18
Saved /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/joint.model.RData
Saved 11 jobProblems.bed files to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/10/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33156338-33268111
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33156338-33268111/segmentations.RData
Writing 4 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33156338-33268111/peaks.bed
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38814164-38818835
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:37986517-38109457
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38814164-38818835/segmentations.RData
Writing 8 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38814164-38818835/peaks.bed
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:37986517-38109457/segmentations.RData
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:37986517-38109457/peaks.bed
   chrom peakStart  peakEnd
1: chr10  33183545 33225439
2: chr10  38815704 38818585
                                                    means
1:                    20.14790, 8.70559,10.62653,11.22846
2: 35.61819,30.63242,28.48421,29.49323,23.78376,20.21659,
                                                                                                      background.peak.means
1:  2.969612, 6.428998, 3.146196, 2.752905, 2.793905, 2.656895, 8.705519,11.228076, 3.696281, 3.046164, 3.011744, 2.852556,
2:  6.596118,10.773608,11.436745,10.402915,12.666458, 5.732340,20.171913,35.547561,28.415081,29.424421,30.558976,23.713940,
   loss.diff            problem.name
1:  443995.4 chr10:18024675-38818835
2:  143820.3 chr10:18024675-38818835
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/11/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33354797-33421265
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33354797-33421265/segmentations.RData 
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33354797-33421265/peaks.bed
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38109457-38175592
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:38868835-38898855
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:38868835-38898855/segmentations.RData 
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:38868835-38898855/peaks.bed
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38109457-38175592/segmentations.RData 
Writing 4 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38109457-38175592/peaks.bed
   chrom peakStart  peakEnd                                   means
1: chr10  38114336 38144928 10.474569,14.302759, 9.712637, 9.604766
                                                                                                      background.peak.means
1:  2.795949, 4.353124, 3.344094, 2.006756, 2.773367, 2.383350,10.388583, 9.677205, 3.492136, 3.010808, 2.908388, 2.439648,
   loss.diff            problem.name
1:  286989.4 chr10:18024675-38818835
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/1/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33061897-33156338
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33061897-33156338/segmentations.RData
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33061897-33156338/peaks.bed
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35698883-35957467
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38807475-38814164
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38807475-38814164/segmentations.RData
Found 8 samples to jointly segment.
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38807475-38814164/peaks.bed
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35698883-35957467/segmentations.RData 
Writing 4 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35698883-35957467/peaks.bed
   chrom peakStart  peakEnd                                   means
1: chr10  35815811 35865666 15.777856,10.307612, 7.563835,10.641861
                                                                                          background.peak.means
1: 3.501468,6.556365,3.109697,2.546602,2.346255,2.415491,5.859119,9.181807,3.259012,2.754066,2.522820,2.470233,
   loss.diff            problem.name
1:  757690.2 chr10:18024675-38818835
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/2/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33432381-33579719
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33432381-33579719/segmentations.RData
Writing 2 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33432381-33579719/peaks.bed
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38205053-38281690
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:38898855-39006555
Found 8 samples to jointly segment.
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38205053-38281690/segmentations.RData 
Writing 4 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38205053-38281690/peaks.bed
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:38898855-39006555/segmentations.RData 
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:38898855-39006555/peaks.bed
   chrom peakStart  peakEnd                                   means
1: chr10  33465624 33560122                       19.02287,10.15034
2: chr10  38234149 38262070 14.736829, 8.791483,10.360195, 7.455428
                                                                                          background.peak.means
1: 1.727625,7.058867,3.379446,2.781774,2.121366,2.457293,1.859472,8.265403,3.396100,2.920938,2.209615,2.447628,
2: 2.447740,3.599237,2.715271,2.497120,2.184667,2.440634,8.791483,7.455428,3.053043,2.964077,2.680026,2.480713,
   loss.diff            problem.name
1:  350632.0 chr10:18024675-38818835
2:  319924.2 chr10:18024675-38818835
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/3/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33579719-33639832
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33579719-33639832/segmentations.RData
Writing 2 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33579719-33639832/peaks.bed
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38281690-38369344
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39014276-39018851
Found 8 samples to jointly segment.
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38281690-38369344/segmentations.RData
Writing 4 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38281690-38369344/peaks.bed
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39014276-39018851/segmentations.RData 
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39014276-39018851/peaks.bed
   chrom peakStart  peakEnd                               means
1: chr10  33599314 33619573                 16.284614, 8.390098
2: chr10  38301200 38354113 17.68864,12.91059,11.31266,11.06900
                                                                                                      background.peak.means
1:             1.661170,6.050801,3.397130,2.513532,2.184396,2.414838,1.681575,8.497546,4.153134,3.732657,2.062570,2.991635,
2:  2.529335, 4.632165, 2.767368, 2.334920, 2.441209, 2.414958,12.908364,11.069643, 3.482589, 3.070531, 2.979009, 2.577399,
   loss.diff            problem.name
1:  114560.5 chr10:18024675-38818835
2:  588097.5 chr10:18024675-38818835
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/4/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33692954-33974944
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33692954-33974944/segmentations.RData
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:33692954-33974944/peaks.bed
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38369344-38415654
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39028372-39045972
Found 8 samples to jointly segment.
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38369344-38415654/segmentations.RData
Writing 4 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38369344-38415654/peaks.bed
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39028372-39045972/segmentations.RData 
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39028372-39045972/peaks.bed
   chrom peakStart  peakEnd                                   means
1: chr10  38384490 38407874 12.758125,13.427087, 9.077147, 9.962325
                                                                                                      background.peak.means
1:  3.205486, 5.897295, 2.959504, 2.797597, 2.699546, 2.504203,12.757643, 9.961945, 3.403686, 3.128918, 3.003677, 2.704537,
   loss.diff            problem.name
1:    226350 chr10:18024675-38818835
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/5/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35069528-35111591
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35069528-35111591/segmentations.RData 
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35069528-35111591/peaks.bed
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38415654-38444134
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39046008-39051330
Found 8 samples to jointly segment.
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38415654-38444134/segmentations.RData
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38415654-38444134/peaks.bed
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39046008-39051330/segmentations.RData 
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39046008-39051330/peaks.bed
NULL
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/6/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35182819-35261002
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35182819-35261002/segmentations.RData
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35182819-35261002/peaks.bed
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38585584-38635440
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39098319-39111384
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39098319-39111384/segmentations.RData
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39098319-39111384/peaks.bed
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38585584-38635440/segmentations.RData
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38585584-38635440/peaks.bed
NULL
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/7/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35262048-35400718
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35262048-35400718/segmentations.RData
Writing 4 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35262048-35400718/peaks.bed
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38635440-38682703
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125132-39125552
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125132-39125552/segmentations.RData
Writing 3 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125132-39125552/peaks.bed
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38635440-38682703/segmentations.RData
Writing 4 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38635440-38682703/peaks.bed
   chrom peakStart  peakEnd                                   means
1: chr10  35289470 35377295 16.043154, 9.346781,10.768847,10.593635
2: chr10  38647169 38668242     20.28107,10.78745,11.39453,10.34305
3: chr10  39125492 39125550              54.17241,37.56897,14.01724
                                                                                                      background.peak.means
1:  2.561595, 5.556745, 2.526872, 2.295353, 2.081763, 2.259985, 9.504121,10.664994, 3.322873, 2.940039, 2.695260, 2.654499,
2:  4.217799, 6.286659, 3.346586, 2.878441, 2.595475, 2.421720,10.922777,11.584350, 3.628435, 2.743791, 2.836444, 2.742542,
3: 18.429804, 8.328562,23.943595,32.071699,33.940065,21.205882,11.375000, 5.109375,18.437500,22.546875,23.750000,12.812500,
    loss.diff            problem.name
1: 631762.605 chr10:18024675-38818835
2: 232365.050 chr10:18024675-38818835
3:   4691.094 chr10:38868835-39154935
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/8/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35400718-35553747
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35400718-35553747/segmentations.RData 
Writing 1 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35400718-35553747/peaks.bed
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38682703-38751087
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125615-39126266
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125615-39126266/segmentations.RData
Writing 1 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39125615-39126266/peaks.bed
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38682703-38751087/segmentations.RData
Writing 4 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38682703-38751087/peaks.bed
   chrom peakStart  peakEnd                                   means
1: chr10  35418163 35503120                                7.934673
2: chr10  38694993 38737960 13.134615,11.821235, 7.067587, 8.308795
3: chr10  39125821 39125907                                16.93023
                                                                                                      background.peak.means
1:             1.885046,6.072636,2.924444,2.280221,2.450111,2.334754,3.327702,7.702999,3.435228,2.880475,2.884755,2.601480,
2:             2.470479,4.220251,2.571852,2.152314,2.249940,2.060629,7.067163,8.308518,2.853945,2.359204,1.938748,2.400512,
3:  5.178384, 5.129650, 9.316216, 9.638260, 9.823730,12.410754, 6.375000, 4.765625, 2.687500,14.664062, 7.875000, 7.726562,
    loss.diff            problem.name
1:  97605.096 chr10:18024675-38818835
2: 222431.236 chr10:18024675-38818835
3:   1802.217 chr10:38868835-39154935
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/jobs/9/jobPeaks.sh 
   1 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35583985-35643040
Found 8 samples to jointly segment.
Writing segmentation and features to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35583985-35643040/segmentations.RData 
Writing 2 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:35583985-35643040/peaks.bed
   2 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38751087-38790664
   3 /    3 joint prediction problems /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39129862-39148318
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39129862-39148318/segmentations.RData
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/jointProblems/chr10:39129862-39148318/peaks.bed
Loading model from /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38751087-38790664/segmentations.RData
Writing 0 peaks to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/jointProblems/chr10:38751087-38790664/peaks.bed
   chrom peakStart  peakEnd               means
1: chr10  35603252 35623366 10.221488, 7.260117
                                                                                          background.peak.means
1: 3.806972,7.517201,3.054579,2.377000,2.554249,2.485045,6.675956,9.318363,3.283927,2.441377,2.457620,2.622171,
   loss.diff            problem.name
1:  82430.51 chr10:18024675-38818835
bash /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/peaks_matrix.tsv.sh 
Reading predicted peaks in 11 jobPeaks.RData files.
Writing peak height matrix to /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/peaks_matrix_height.tsv ( 16 peaks x 8 samples )
ReadRead 16 labels.
 12 labels.
Read 24 joint problems, plotting 6 in chunk.
Read 24 joint problems, plotting 2 in chunk.
Read 8 samples of coverage.
Read 4 samples of separate peak predictions.
Read 1 joint peak predictions.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/chunks/chr10:35182820-35398459/figure-predictions-zoomout.png
Read 8 samples of coverage.
Read 4 samples of separate peak predictions.
Read 3 joint peak predictions.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/chunks/chr10:33061897-33974942/figure-predictions-zoomout.png
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/chunks/chr10:35182820-35398459/figure-predictions.png
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/chunks/chr10:33061897-33974942/figure-predictions.png
Read 16 labels.
Read 20 labels.
Read 24 joint problems, plotting 4 in chunk.
Read 24 joint problems, plotting 6 in chunk.
Read 8 samples of coverage.
Read 4 samples of separate peak predictions.
Read 2 joint peak predictions.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/chunks/chr10:38585584-38790663/figure-predictions-zoomout.png
Read 8 samples of coverage.
Read 4 samples of separate peak predictions.
Read 4 joint peak predictions.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/chunks/chr10:38041023-38444133/figure-predictions-zoomout.png
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/chunks/chr10:38585584-38790663/figure-predictions.png
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/chunks/chr10:38041023-38444133/figure-predictions.png
Read 16 labels.
Read 12 labels.
Read 9 joint problems, plotting 4 in chunk.
Read 24 joint problems, plotting 2 in chunk.
Read 8 samples of coverage.
Read 7 samples of separate peak predictions.
Read 1 joint peak predictions.
Read 8 samples of coverage.
Read 7 samples of separate peak predictions.
Read 2 joint peak predictions.
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/chunks/chr10:38807475-38819342/figure-predictions-zoomout.png
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/chunks/chr10:39098319-39140858/figure-predictions-zoomout.png
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:18024675-38818835/chunks/chr10:38807475-38819342/figure-predictions.png
Writing /tmp/RtmpWM4zxx/PeakSegPipeline-test/demo/problems/chr10:38868835-39154935/chunks/chr10:39098319-39140858/figure-predictions.png
<!-- html table generated in R 3.4.1 by xtable 1.8-2 package -->
<!-- Fri Oct  6 14:16:52 2017 -->
<table border=1>
<tr> <th>  </th> <th> peak </th> <th> peakBases </th> <th> loss.diff </th> <th> samples </th>  </tr>
  <tr> <td align="right"> 1 </td> <td> 
<a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:35035856-35885426">chr10:35418163-35503120</a>
 </td> <td align="right"> 84957 </td> <td align="right"> 97605.10 </td> <td> kidney:1 </td> </tr>
   </table>
<!-- html table generated in R 3.4.1 by xtable 1.8-2 package -->
<!-- Fri Oct  6 14:16:59 2017 -->
<table border=1>
<tr> <th>  </th> <th> chunk </th> <th> image </th>  </tr>
  <tr> <td align="right"> 1 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:33061897-33974942">chr10:33061897-33974942</a> </td> <td> 
<a href="problems/chr10:18024675-38818835/chunks/chr10:33061897-33974942/figure-predictions.png">
  <img src="problems/chr10:18024675-38818835/chunks/chr10:33061897-33974942/figure-predictions-thumb.png" />
</a>
 </td> </tr>
  <tr> <td align="right"> 2 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:35182820-35398459">chr10:35182820-35398459</a> </td> <td> 
<a href="problems/chr10:18024675-38818835/chunks/chr10:35182820-35398459/figure-predictions.png">
  <img src="problems/chr10:18024675-38818835/chunks/chr10:35182820-35398459/figure-predictions-thumb.png" />
</a>
 </td> </tr>
  <tr> <td align="right"> 3 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:38041023-38444133">chr10:38041023-38444133</a> </td> <td> 
<a href="problems/chr10:18024675-38818835/chunks/chr10:38041023-38444133/figure-predictions.png">
  <img src="problems/chr10:18024675-38818835/chunks/chr10:38041023-38444133/figure-predictions-thumb.png" />
</a>
 </td> </tr>
  <tr> <td align="right"> 4 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:38585584-38790663">chr10:38585584-38790663</a> </td> <td> 
<a href="problems/chr10:18024675-38818835/chunks/chr10:38585584-38790663/figure-predictions.png">
  <img src="problems/chr10:18024675-38818835/chunks/chr10:38585584-38790663/figure-predictions-thumb.png" />
</a>
 </td> </tr>
  <tr> <td align="right"> 5 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:38807475-38819342">chr10:38807475-38819342</a> </td> <td> 
<a href="problems/chr10:18024675-38818835/chunks/chr10:38807475-38819342/figure-predictions.png">
  <img src="problems/chr10:18024675-38818835/chunks/chr10:38807475-38819342/figure-predictions-thumb.png" />
</a>
 </td> </tr>
  <tr> <td align="right"> 6 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:39098319-39140858">chr10:39098319-39140858</a> </td> <td> 
<a href="problems/chr10:38868835-39154935/chunks/chr10:39098319-39140858/figure-predictions.png">
  <img src="problems/chr10:38868835-39154935/chunks/chr10:39098319-39140858/figure-predictions-thumb.png" />
</a>
 </td> </tr>
   </table>
<!-- html table generated in R 3.4.1 by xtable 1.8-2 package -->
<!-- Fri Oct  6 14:16:59 2017 -->
<table border=1>
<tr> <th>  </th> <th> problem </th> <th> peak.regions </th> <th> peak.samples </th> <th> labeled.chunks </th> <th> labeled.regions </th> <th> labels </th>  </tr>
  <tr> <td align="right"> 1 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:60000-17974675">chr10:60000-17974675</a> </td> <td align="right">  </td> <td align="right">  </td> <td align="right">   0 </td> <td align="right">   0 </td> <td align="right">   0 </td> </tr>
  <tr> <td align="right"> 2 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:18024675-38818835">chr10:18024675-38818835</a> </td> <td align="right">  14 </td> <td align="right">  51 </td> <td align="right">   5 </td> <td align="right">  19 </td> <td align="right">  76 </td> </tr>
  <tr> <td align="right"> 3 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:38868835-39154935">chr10:38868835-39154935</a> </td> <td align="right">   2 </td> <td align="right">   4 </td> <td align="right">   1 </td> <td align="right">   4 </td> <td align="right">  16 </td> </tr>
  <tr> <td align="right"> 4 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:42746000-46426964">chr10:42746000-46426964</a> </td> <td align="right">  </td> <td align="right">  </td> <td align="right">   0 </td> <td align="right">   0 </td> <td align="right">   0 </td> </tr>
  <tr> <td align="right"> 5 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:47529169-47792476">chr10:47529169-47792476</a> </td> <td align="right">  </td> <td align="right">  </td> <td align="right">   0 </td> <td align="right">   0 </td> <td align="right">   0 </td> </tr>
  <tr> <td align="right"> 6 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:47892476-48055707">chr10:47892476-48055707</a> </td> <td align="right">  </td> <td align="right">  </td> <td align="right">   0 </td> <td align="right">   0 </td> <td align="right">   0 </td> </tr>
  <tr> <td align="right"> 7 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:48105707-49095536">chr10:48105707-49095536</a> </td> <td align="right">  </td> <td align="right">  </td> <td align="right">   0 </td> <td align="right">   0 </td> <td align="right">   0 </td> </tr>
  <tr> <td align="right"> 8 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:49195536-51137410">chr10:49195536-51137410</a> </td> <td align="right">  </td> <td align="right">  </td> <td align="right">   0 </td> <td align="right">   0 </td> <td align="right">   0 </td> </tr>
  <tr> <td align="right"> 9 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:51187410-51398845">chr10:51187410-51398845</a> </td> <td align="right">  </td> <td align="right">  </td> <td align="right">   0 </td> <td align="right">   0 </td> <td align="right">   0 </td> </tr>
  <tr> <td align="right"> 10 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:51448845-125869472">chr10:51448845-125869472</a> </td> <td align="right">  </td> <td align="right">  </td> <td align="right">   0 </td> <td align="right">   0 </td> <td align="right">   0 </td> </tr>
  <tr> <td align="right"> 11 </td> <td> <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?position=chr10:125919472-128616069">chr10:125919472-128616069</a> </td> <td align="right">  </td> <td align="right">  </td> <td align="right">   0 </td> <td align="right">   0 </td> <td align="right">   0 </td> </tr>
   </table>
Warning message:
In checkSingleShowSelectedValue(meta$selectors) :
  showSelected variables with only 1 level: chrom.box
There were 50 or more warnings (use warnings() to see the first 50)
> test_that("index.html is created", {
+   expect_true(file.exists(index.html))
+ })
> 
> if(interactive()){
+   
+   ## Post-processing to explain the output.
+   joint.problems.dt <- fread(paste("cat", file.path(
+     demo.dir, "problems", "*", "jointProblems.bed")))
+   setnames(joint.problems.dt, c("chrom", "problemStart", "problemEnd"))
+   peaks.glob <- file.path(
+     demo.dir, "problems", "*", "jointProblems", "*", "peaks.bed")
+   ##Sys.glob(peaks.glob)
+   joint.peaks.dt <- fread(paste("cat", peaks.glob))
+   setnames(
+     joint.peaks.dt,
+     c("chrom", "peakStart", "peakEnd", "sample.path", "mean"))
+   joint.peaks.dt[, sample.id := sub(".*/", "", sample.path)]
+   joint.peaks.dt[, sample.group := sub("/.*", "", sample.path)]
+   chunks.dt <- fread(paste("cat", file.path(
+     demo.dir, "problems", "*", "chunks", "*", "chunk.bed")))
+   setnames(chunks.dt, c("chrom", "chunkStart", "chunkEnd"))
+   all.problems <- fread(file.path(demo.dir, "problems.bed"))
+   setnames(all.problems, c("chrom", "problemStart", "problemEnd"))
+   data.start <- min(chunks.dt$chunkStart)
+   data.end <- max(chunks.dt$chunkEnd)
+   two.problems <- all.problems[!(
+     problemEnd < data.start |
+     data.end < problemStart),]
+   both.problems <- rbind(
+     data.table(two.problems, y="separate problems"),
+     data.table(joint.problems.dt, y="joint problems"))
+ 
+   limits.list <- list(
+     c(34, 35),
+     c(35, 36),
+     c(36, 37),
+     c(37, 38),
+     c(38, 39))
+   limits.dt <- data.table(matrix(unlist(limits.list)*1e6, ncol=2, byrow=TRUE))
+   setnames(limits.dt, c("plotStart", "plotEnd"))
+   limits.dt$y <- "plots in un-labeled regions"
+ 
+   labels.bed.vec <- Sys.glob(file.path(
+     demo.dir, "samples", "*", "*", "labels.bed"))
+   all.labels.list <- list()
+   for(labels.bed in labels.bed.vec){
+     sample.dir <- dirname(labels.bed)
+     sample.id <- basename(sample.dir)
+     group.dir <- dirname(sample.dir)
+     sample.group <- basename(group.dir)
+     sample.labels <- fread(labels.bed)
+     setnames(sample.labels, c("chrom", "labelStart", "labelEnd", "annotation"))
+     all.labels.list[[labels.bed]] <- data.table(
+       sample.id, sample.group, sample.labels)
+   }
+   all.labels <- do.call(rbind, all.labels.list)
+ 
+   input.labels <- all.labels[sample.group=="Input", list(
+     prop.noPeaks=mean(annotation=="noPeaks")
+   ), by=.(labelStart, labelEnd)]
+   setkey(input.labels, labelStart, labelEnd)
+   input.pred <- joint.peaks.dt[, list(
+     n.Input=sum(sample.group=="Input")
+   ), by=.(peakStart, peakEnd)]
+   setkey(input.pred, peakStart, peakEnd)
+   labeled.input <- foverlaps(input.pred, input.labels, nomatch=0L)
+   thresh.dt <- labeled.input[, data.table(WeightedROC(
+     n.Input, ifelse(prop.noPeaks==0, 1, -1)))]
+   thresh.best <- thresh.dt[which.min(FP+FN),]
+   ## threshold is smallest n.Input that is classified as non-specific.
+   setkey(joint.peaks.dt, peakStart, peakEnd)
+   peaks.with.counts <- input.pred[joint.peaks.dt]
+   peaks.with.counts[, specificity := ifelse(
+     n.Input >= thresh.best$threshold, "non-specific", "specific")]
+ 
+   gg <- ggplot()+
+     coord_cartesian(xlim=c(data.start, data.end)/1e3, expand=TRUE)+
+     geom_segment(aes(
+       problemStart/1e3, y,
+       xend=problemEnd/1e3, yend=y),
+       color="blue",
+       data=both.problems)+
+     geom_point(aes(
+       problemStart/1e3, y),
+       color="blue",
+       data=both.problems)+
+     geom_tallrect(aes(
+       xmin=chunkStart/1e3, xmax=chunkEnd/1e3),
+       alpha=0.1,
+       data=chunks.dt)+
+     geom_segment(aes(
+       plotStart/1e3, y,
+       xend=plotEnd/1e3, yend=y),
+       data=limits.dt)+
+     geom_point(aes(
+       plotStart/1e3, y),
+       data=limits.dt)+
+     geom_point(aes(
+       peakStart/1e3, sample.path, color=specificity),
+       data=peaks.with.counts)+
+     geom_segment(aes(
+       peakStart/1e3, sample.path,
+       xend=peakEnd/1e3, yend=sample.path, color=specificity),
+       data=peaks.with.counts)+
+     ylab("")+
+     xlab("position on chr10 (kb = kilo bases)")+
+     scale_color_manual(values=c("non-specific"="red", specific="deepskyblue"))
+   png(file.path(demo.dir, "figure-demo-overview.png"), res=100, h=200, w=1000)
+   print(gg)
+   dev.off()
+ 
+   coverage.bigWig.vec <- Sys.glob(file.path(
+     demo.dir, "samples", "*", "*", "coverage.bigWig"))
+   ann.colors <-
+     c(noPeaks="#f6f4bf",
+       peakStart="#ffafaf",
+       peakEnd="#ff4c4c",
+       peaks="#a445ee")
+   img.list <- list()
+   for(limit.i in seq_along(limits.list)){
+     limit.vec <- limits.list[[limit.i]]*1e6
+     print(limit.vec)
+     coverage.list <- list()
+     for(coverage.bigWig in coverage.bigWig.vec){
+       sample.dir <- dirname(coverage.bigWig)
+       sample.id <- basename(sample.dir)
+       group.dir <- dirname(sample.dir)
+       sample.group <- basename(group.dir)
+       cmd <- sprintf(
+         "bigWigToBedGraph -chrom=chr10 -start=%d -end=%d %s /dev/stdout",
+         limit.vec[1], limit.vec[2],
+         coverage.bigWig)
+       sample.coverage <- fread(cmd)
+       setnames(sample.coverage, c("chrom", "chromStart", "chromEnd", "count"))
+       coverage.list[[coverage.bigWig]] <- data.table(
+         sample.id, sample.group, sample.coverage)
+     }
+     coverage <- do.call(rbind, coverage.list)
+ 
+     show.peaks <- joint.peaks.dt[
+       !(peakEnd < limit.vec[1] | limit.vec[2] < peakStart),]
+     show.labels <- all.labels[
+       !(labelEnd < limit.vec[1] | limit.vec[2] < labelStart),]
+ 
+     gg <- ggplot()+
+       theme_bw()+
+       theme(panel.margin=grid::unit(0, "lines"))+
+       facet_grid(sample.group + sample.id ~ ., scales="free")+
+       geom_tallrect(aes(
+         xmin=labelStart/1e3, 
+         xmax=labelEnd/1e3,
+         fill=annotation), 
+         alpha=0.5,
+         data=show.labels)+
+       scale_fill_manual(values=ann.colors)+
+       scale_y_continuous(
+         "aligned read coverage",
+         breaks=function(limits){
+           lim <- floor(limits[2])
+           if(lim==0){
+             Inf
+           }else{
+             lim
+           }
+         })+
+       scale_x_continuous(paste(
+         "position on",
+         coverage$chrom[1],
+         "(kb = kilo bases)"))+
+       geom_step(aes(
+         chromStart/1e3, count),
+         color="grey50",
+         data=coverage)+
+       coord_cartesian(xlim=limit.vec/1e3, expand=FALSE)
+     if(nrow(show.peaks)){
+       gg <- gg+
+         geom_point(aes(
+           peakStart/1e3, 0),
+           color="deepskyblue",
+           size=3,
+           data=show.peaks)+
+         geom_segment(aes(
+           peakStart/1e3, 0,
+           xend=peakEnd/1e3, yend=0),
+           color="deepskyblue",
+           size=3,
+           data=show.peaks)
+     }
+     f <- sprintf(
+       "%s/figure-demo-%d-%d.png",
+       demo.dir,
+       limit.vec[1]/1e6, limit.vec[2]/1e6)
+     png(f, res=100, width=1000, height=600)
+     print(gg)
+     dev.off()
+ 
+     img.list[[limit.i]] <- sprintf(
+       '<p><img src="%s" /></p>',
+       basename(f))
+   }
+ 
+   index.lines <- readLines(index.html)
+   new.index.lines <- c('
+ <h2>Explanation of results below</h2>
+ <ul>
+   <li>
+     PeakSegFPOP + PeakSegJoint were trained using four labeled samples
+     (two H3K36me3 samples, two Input samples). These labeled samples
+     have colored rectangular labels/annotations in the plots below,
+     which indicate genomic regions where a scientist has visually
+     determined presence or absence of peaks.
+   </li>
+   <li>
+     The black peak predictions represent the PeakSegFPOP model, which
+     predicts peaks separately for each sample. These peaks do not
+     occur in the exact same positions across samples, but are clustered
+     together to define "joint problems" where the PeakSegJoint model
+     is fit to all samples.
+   </li>
+   <li>
+     The blue peak predictions represent the PeakSegJoint model, which
+     predicts peaks separately for each genomic region, but jointly
+     across all samples. These peaks occur in the exact same positions
+     across samples, and are reported in the final output files
+ (<a href="peaks_summary.tsv">peaks_summary.tsv</a>,
+    <a href="peaks_matrix.tsv">peaks_matrix.tsv</a>).
+   </li>
+   <li>
+     The models were used to predict peaks in eight samples,
+     four of which have no
+     labels. The un-labeled samples appear without any colored
+     rectangles in the plots below, and can be used for evaluating the
+     accuracy of the learned model. For example, consider the genomic region below:</li>
+ <img src="problems/chr10:18024675-38818835/chunks/chr10:33061897-33974942/figure-predictions.png" />
+   <li>On the left, the model predicted a common peak in all bcell and kidney samples
+  (even though this peak was not labeled in any of the samples).</li>
+   <li>In the middle, the model predicted a common peak in the two kidney samples,
+   and no corresponding peak in the two bcell samples
+ (only one of the two bcell samples was labeled as having noPeaks,
+  and only one of the two kidney samples was labeled as having a peakStart and peakEnd).</li>
+ </ul>
+ ', index.lines, '
+ <h2>More plots</h2>
+ <p>The plots below are usually not included in the output,
+ but we added them here, so you can see peak predictions
+ at all genomic regions that have coverage in this data set.</p>
+ <img src="figure-demo-overview.png" />
+ ', unlist(img.list))
+   writeLines(new.index.lines, index.html)
+   browseURL(index.html)
+ 
+ }
> 
tdhock@recycled:~/R/PeakSegPipeline(master)$ 
tdhock@recycled:~/R/PeakSegPipeline.wiki(master)$ R -e 'library(PeakSegPipeline);options(width=100);devtools::session_info()'

R version 3.4.1 (2017-06-30) -- "Single Candle"
Copyright (C) 2017 The R Foundation for Statistical Computing
Platform: i686-pc-linux-gnu (32-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under certain conditions.
Type 'license()' or 'licence()' for distribution details.

  Natural language support but running in an English locale

R is a collaborative project with many contributors.
Type 'contributors()' for more information and
'citation()' on how to cite R or R packages in publications.

Type 'demo()' for some demos, 'help()' for on-line help, or
'help.start()' for an HTML browser interface to help.
Type 'q()' to quit R.

> library(PeakSegPipeline);options(width=100);devtools::session_info()
Session info --------------------------------------------------------------------------------------
 setting  value                       
 version  R version 3.4.1 (2017-06-30)
 system   i686, linux-gnu             
 ui       X11                         
 language en_US                       
 collate  en_US.UTF-8                 
 tz       Canada/Eastern              
 date     2017-10-06                  

Packages ------------------------------------------------------------------------------------------
 package         * version    date       source                                  
 animint2          2017.06.13 2017-08-23 local                                   
 base            * 3.4.1      2017-08-02 local                                   
 colorspace        1.3-0      2016-11-01 R-Forge (R 3.3.1)                       
 compiler          3.4.1      2017-08-02 local                                   
 data.table        1.10.5     2017-08-28 Github (Rdatatable/data.table@a869907)  
 datasets        * 3.4.1      2017-08-02 local                                   
 devtools          1.13.2     2017-06-02 cran (@1.13.2)                          
 digest            0.6.12     2017-01-27 cran (@0.6.12)                          
 geometry          0.3-6      2015-09-09 CRAN (R 3.2.2)                          
 ggplot2           2.1.0      2017-03-25 Github (faizan-khan-iit/ggplot2@5fb99d0)
 ggplot2Animint    2.1.0.99   2017-08-16 Github (faizan-khan-iit/ggplot2@e62066b)
 graphics        * 3.4.1      2017-08-02 local                                   
 grDevices       * 3.4.1      2017-08-02 local                                   
 grid              3.4.1      2017-08-02 local                                   
 gtable            0.2.0      2016-02-26 CRAN (R 3.2.2)                          
 magic             1.5-6      2013-11-20 CRAN (R 3.2.2)                          
 memoise           1.1.0      2017-04-21 cran (@1.1.0)                           
 methods         * 3.4.1      2017-08-02 local                                   
 munsell           0.4.3      2016-02-13 CRAN (R 3.2.2)                          
 namedCapture      2017.01.15 2017-04-29 Github (tdhock/namedCapture@1da425b)    
 parallel          3.4.1      2017-08-02 local                                   
 PeakError         2017.06.19 2017-06-21 local                                   
 PeakSegJoint      2017.08.11 2017-08-29 local                                   
 PeakSegPipeline * 2017.09.01 2017-10-06 local                                   
 penaltyLearning   2017.07.12 2017-08-07 local                                   
 plyr              1.8.4      2016-06-08 CRAN (R 3.2.2)                          
 Rcpp              0.12.12    2017-07-15 cran (@0.12.12)                         
 scales            0.4.1      2016-11-09 CRAN (R 3.3.1)                          
 stats           * 3.4.1      2017-08-02 local                                   
 utils           * 3.4.1      2017-08-02 local                                   
 WeightedROC       2017.08.25 2017-08-25 local                                   
 withr             2.0.0      2017-07-28 cran (@2.0.0)                           
 xtable            1.8-2      2016-01-26 R-Forge (R 3.2.2)                       
> 
> 
tdhock@recycled:~/R/PeakSegPipeline.wiki(master)$ 
```
