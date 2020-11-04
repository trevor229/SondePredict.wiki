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

