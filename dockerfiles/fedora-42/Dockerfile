FROM docker.io/library/fedora:42

RUN dnf install -y \
    ccache \
    cmake \
    git \
    libavcodec-free-devel \
    libavfilter-free-devel \
    libavformat-free-devel \
    libavutil-free-devel \
    libswscale-free-devel \
    libswresample-free-devel \
    libcmocka-devel \
    libedit-devel \
    elfutils-libelf-devel \
    json-c-devel \
    lua-devel \
    libpng-devel \
    qt5-qtbase-devel \
    SDL2-devel \
    libsqlite3x-devel \
    libzip-devel \
    qt5-qtmultimedia-devel \
    qt5-qttools-devel \
    qt5-qttools \
    && dnf clean all \
    && rm -rf /var/cache/dnf

RUN useradd mgba -m
RUN mkdir -p /home/mgba/.ccache && chown mgba:mgba /home/mgba/.ccache
VOLUME /home/mgba/src /home/mgba/.ccache
USER mgba
WORKDIR /home/mgba/src
RUN git config --global --add safe.directory /home/mgba/src
ENV PATH=/usr/lib/ccache:$PATH
ENV BUILD_DIR=build-fedora42
CMD mkdir -p "$BUILD_DIR" && cd "$BUILD_DIR" && cmake .. $CMAKE_FLAGS && make install DESTDIR=install
