
Obtain foreaxample binutils-2.36.1.tar.bz2 and gcc-10.3.0.tar.gz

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
