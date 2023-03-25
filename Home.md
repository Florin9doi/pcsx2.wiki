# How to build

## Ubuntu 22.04 LTS

<!-- Quick start guide. Please create a new section if you're willing to create a more in-deep guide. -->
```shell
sudo apt install git cmake g++ libpcap0.8-dev liblzma-dev libegl-dev libpng-dev qt6-tools-dev qt6-l10n-tools qt6-tools-dev-tools qt6-base-private-dev libcurl4-openssl-dev libsoundtouch-dev libudev-dev libaio-dev

git clone --recurse-submodules -j$(nproc) https://github.com/PCSX2/pcsx2.git
mkdir -p pcsx2/build && cd pcsx2/build
cmake .. -DWAYLAND_API=OFF
make -j$(nproc)

touch bin/portable.ini
./bin/pcsx2-qt
```