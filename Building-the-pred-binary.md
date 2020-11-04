## 1. Install the Python Wrapper
Clone this repository with:
```
$ git clone https://github.com/darksidelemm/cusf_predictor_wrapper.git
```

The wind data downloader script depends on python-gdal, which needs gdal installed.
GDAL may need to be installed separately using the system package manager, for example:
```
Debian/Ubuntu: apt-get install python-gdal
OSX (Macports): port install gdal +grib
Windows (Anaconda Python): conda install gdal
```
Note that on Windows you also need to install the [Visual C++ 2008 Redistributable](https://www.microsoft.com/en-us/download/details.aspx?id=26368&ranMID=24542&ranEAID=TnL5HPStwNw&ranSiteID=TnL5HPStwNw-LlmdBk4XVrcPuOVDR8ONKA&tduid=(01174a65b485bdf3885d3de68395d4e3)(256380)(2459594)(TnL5HPStwNw-LlmdBk4XVrcPuOVDR8ONKA)()) for GDAL to import in Python correctly.

The custpredict python package can then be installed in the usual Python way:
```
$ cd cusf_predictor_wrapper
$ sudo python setup.py install
```

This should grab the other required Python dependencies, but if not, they are:
 * python-dateutil
 * shapely
 * fastkml
 * python-gdal (which may have been installed via apt-get previously)


## 2. Building the Predictor
The predictor itself is a binary ('pred'), which we (currently) build seperately, using CMake.
You may need to install `cmake` and `libglib2.0-dev` via your package manager before building, i.e.
```
$ sudo apt-get install cmake libglib2.0-dev
```

Then, from within the cusf_predictor_wrapper directory, run the following to build the predictor binary:

```
$ cd src
$ mkdir build
$ cd build
$ cmake ../
$ make
```


The `pred` binary then needs to be copied into the 'apps' directory, or somewhere else useful, i.e.
```
$ cp pred ../../apps/
```

