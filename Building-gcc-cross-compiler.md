
Obtain foreaxample binutils-2.36.1.tar.bz2 and gcc-10.3.0.tar.gz and https://github.com/leakingmemory/jeokernel/blob/master/gcc-no-redsone.patch

<pre>
tar xjvf binutils-2.36.1.tar.bz2
mkdir build-binutils
cd build-binutils
../binutils-2.36.1/configure --target=x86_64-elf64 --prefix="${HOME}/opt/cross" --with-sysroot --disable-nls --disable-werror
make
make install
cd ..
tar xzvf gcc-10.3.0.tar.gz
cd gcc-10.3.0
</pre>

Now we need to configure gcc without red-zone.

<pre>
patch -p0 < ../gcc-no-redsone.patch
cd ..
mkdir build-gcc
cd build-gcc
../gcc-10.3.0/configure --target=x86_64-elf64 --prefix="${HOME}/opt/cross" --disable-nls --enable-languages=c,c++ --without-headers
make all-gcc
make all-target-libgcc
make install-gcc
make install-target-libgcc
</pre>
