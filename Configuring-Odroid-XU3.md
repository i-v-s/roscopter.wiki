    cd /usr/lib/arm-linux-gnueabihf/mali-egl
    ln -s libmali.so libOpenCL.so
    ln -s /usr/lib/arm-linux-gnueabihf/mali-egl/libOpenCL.so /usr/lib/libOpenCL.so
    ldconfig

    export LD_LIBRARY_PATH=/usr/lib/arm-linux-gnueabihf/mali-egl