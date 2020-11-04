## 1. Install the Python Wrapper
Clone this repository with:
```
$ git clone https://github.com/trevor229/SondePredict.git
```

The wind data downloader script depends on python-gdal, which needs gdal installed.
GDAL may need to be installed separately using the system package manager, for example:
```
Debian/Ubuntu: apt-get install python-gdal
```

The custpredict python package can then be installed in the usual Python way:
```
$ cd SondePredict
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


The `pred` binary then needs to be copied into the 'apps' directory for SondePredict to work
```
$ cp pred ../../apps/
```

