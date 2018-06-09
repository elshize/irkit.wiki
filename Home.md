# Documentation

Visit https://elshize.github.io/irkit/docs/html/ for Doxygen documentation.

# Build Dependencies

* Boost,
* ZLIB,
* [gumbo-parser](https://github.com/google/gumbo-parser).

The rest of the dependencies will be fetched automatically. See `submodules` directory for more details.

# Installation

Use `cmake` to build, run tests, and install the library.

```bash
cd build_folder  # where you want it built
cmake src_folder # the root of the cloned repository
cmake --build .  # build
ctest            # run tests (optional)
sudo cmake --build . --target install  # install
```