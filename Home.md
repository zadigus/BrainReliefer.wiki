# Brain Reliefer

The Brain Reliefer application basically manages lists of things to do and assign those things to specific lists based on the intention behind what there is to do. The manipulation of lists is implemented by means of the [XSD/e library](http://www.codesynthesis.com/products/xsde/) which is a light-weight XSD library. 
 
The XSD/e library depends on the following third-party libraries:

* [ICU](http://site.icu-project.org)
* [Xerces-c](https://xerces.apache.org/xerces-c)
* [Boost](http://www.boost.org)

The GUI building blocks are implemented with [Qt](https://www.qt.io/).

The Brain Reliefer application is intended to run on all platforms. Currently, however, only the following platforms have been tested:

* Ubuntu 16.04 LTS
* Android 6.0

## Compilation

Basically, all the necessary build steps are implemented in these [scripts](https://github.com/zadigus/BrainReliefer/blob/master/config/cross-compilation/). Cross-compilation of all the third-party libraries is a bit technical.


