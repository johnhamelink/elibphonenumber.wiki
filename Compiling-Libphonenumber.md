## OSX

[There is a PR outstanding in Homebrew][1] which will allow you to run `brew install libphonenumber`. While we're waiting for it to be merged, you can get libphonenumber right now by running:

```sh
brew install https://raw.githubusercontent.com/johnhamelink/homebrew/libphonenumber/Library/Formula/libphonenumber.rb
```


## ArchLinux

[Arch has libphonenumber in its AUR][1]. You can use your favourite method to install libphonenumber using the PKGBUILD provided by the AUR package as you'd normally do, and it should "just work" for you.

## Ubuntu

On ubuntu, before compiling libphonenumber, you need the following dependencies:

```sh
# Works on Ubuntu Vivid and up
sudo apt-get install -y cmake cmake-curses-gui libprotobuf-dev \
                        libgtest-dev libre2-dev libicu-dev \
                        libboost-dev libboost-thread-dev \
                        libboost-system-dev protobuf-compiler \
                        git
```

You can run the following to build a `.deb` for ubuntu:

```bash
#!/usr/bin/env bash

LIB_PHONE_NUMBER_REPO=https://github.com/googlei18n/libphonenumber.git
LIB_PHONE_NUMBER_REV=master
BUILD_NUMBER=0

function log()
{
  echo " -> $1"
}

log "Checking out Repo"
git clone --depth=1 -b ${LIB_PHONE_NUMBER_REV} ${LIB_PHONE_NUMBER_REPO}

mkdir -p libphonenumber/cpp/build
cd libphonenumber/cpp/build

export CFLAGS=-fPIC
export CXXFLAGS=-fPIC

log "Adding Debian packaging information to CMakeLists.txt"

echo 'set(CPACK_GENERATOR "DEB")' >> ../CMakeLists.txt
echo 'set(CPACK_DEBIAN_PACKAGE_MAINTAINER "John Hamelink")' >> ../CMakeLists.txt
echo 'set(CPACK_DEBIAN_PACKAGE_SHLIBDEPS true)' >> ../CMakeLists.txt
echo "set(CPACK_DEBIAN_PACKAGE_VERSION \"\${libphonenumber_VERSION_MAJOR}.\${libphonenumber_VERSION_MINOR}.${BUILD_NUMBER}\")" >> ../CMakeLists.txt
echo 'set(CPACK_PACKAGE_FILE_NAME "libphonenumber-${CPACK_DEBIAN_PACKAGE_VERSION}-Linux")' >> ../CMakeLists.txt
echo "include(CPack)" >> ../CMakeLists.txt

log "Producing Makefile"
cmake ..

log "Building Package"
make package
```

[1]:https://aur.archlinux.org/packages/libphonenumber
[2]:https://github.com/Homebrew/homebrew/pull/48040