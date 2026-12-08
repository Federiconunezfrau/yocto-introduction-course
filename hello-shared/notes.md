# Homework — Cross-Compiled C Application and Shared Library

## Toolchain used

The toolchain used was the same one from the lesson, obtained through this commands:

```
wget https://toolchains.bootlin.com/downloads/releases/toolchains/aarch64/tarballs/aarch64-- glibc--stable-2024.05-1.tar.xz 
tar -xf aarch64--glibc--stable-2024.05-1.tar.xz
```
From `aarch64--glibc--stable-2024.05-1/README.txt` downloaded with the toolchain
```
aarch64--glibc--stable-2024.05-1

This is a toolchain provided by the https://toolchains.bootlin.com/
service. This toolchain was built using Buildroot.
```
## Build command

The Makefile provided in the community forums was used. First the toolchain's `/bin` directory was added to the PATH. Then the `make` command was used for building with the Makefile:

```bash
export PATH=$PWD/aarch64--glibc--stable-2024.05-1/bin:$PATH
make
```

This builds the `hello` executable and the shared library `libmessage.so`. As both are built for a different architecture, AArch64 Linux, it couldn't be executed in the host PC:

```bash
bash: ./hello: cannot execute binary file: Exec format error
```

## Question from section 2. Describe the build in a Makefile

### Which compiler option produces position-independent code, and why is it used for shared-library objects?

The compiler option that produces position independent code is the `-fPIC` flag used for the message.o object. Documentation about this flag can be found [here](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html).

The flag generates position independent code in the sense that the address of shared symbols are not fixed at build time. Instead, the compiler adds entries to the `.got` which are filled by the runtime dynamic loader with the real address of those shared symbols. The code, instead of accessing the address of those symbols directly, first fetches them from the `.got` section. This allows the shared library to be loaded by several processes at different virtual addresses.

## Question from section 3. Cross-compile and verify the architecture

### Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

This is because, as for the case of this assignment, we are using a cross-compilation toolchain that can build binaries for other architectures rather than the one of the host PC, where that toolchain is being used.

## Questions from section 4. Inspect the dynamic linkage
### Which NEEDED entry in hello records its dependency on your library?

The following command was used for parsing the dynamic section of the hello binary:

```bash
aarch64-linux-readelf -d hello
```

The output can be found in line 4 of `readelf_hello.txt`:
```
0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
```

### Where is print_message undefined, and where is it defined?

The following command parses and prints sections .dynsym and .symtab of the hello binary file:

```bash
aarch64-linux-readelf -s hello
```

The output can be found in lines 12 and 25 of `readelf_hello.txt`, showing that function `print_message` is undefined:

```
Section .dynsym:
6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message

Section .symtab:
82: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
```

As this symbol is undefined and is under the .dynsym section, then it will be loaded at runtime from the `libmessage.so` shared library.

The opposite happens with libmessage.so, the `print_message` symbol is defined under the .dynsym section, indicating that it is defined there to be loaded at runtime:

```bash
aarch64-linux-readelf -s libmessage.so
```

The output can be found in lines 19 and 92 of `readelf_libmessage.txt`, showing that function `print_message` is defined:

```
Section .dynsym:
8: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message

Section .symtab:
69: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
```

### Which library supplies the C output routine used by message.c?

The library is glibc and can be found in lines 17 and 94 of `readelf_libmessage.txt`:

```
Section .dynsym:
6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)

Section .symtab:
71: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17
```

Also by running:

```bash
aarch64-linux-readelf -d libmessage.so
```

The dynamic section is parsed, showing that glibc is a needed shared library:

```
0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

### How will the runtime dynamic loader find libmessage.so after the two files are copied to another machine?

This is set in the makefile's target hello:

```
$(TARGET): main.o $(LIBRARY)
	$(CC) $(LDFLAGS) -o $@ main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN' $(LDLIBS)
```

This expands to:

```
aarch64-linux-gcc -o hello main.o -L. -lmessage -Wl,-rpath,'$ORIGIN'
```

The -L flag is used for [adding a directory to the list of directories to be searched for -l](https://gcc.gnu.org/onlinedocs/gcc/Directory-Options.html). In this case the dot represents the current directory. The "-l" flag indicates the name of the shared library without the ".so" extension.

The "-Wl" flag [passes options to the linker](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html) and the -rpath option is explained in the toolchain linker's help, which can be printed out by running:

```bash
aarch64-linux-ld --help | grep "rpath"

                              Just link symbols (if directory, same as --rpath)
  -rpath PATH                 Set runtime shared library search path
  -rpath-link PATH            Set link time shared library search path

```
While the "-L" flag is used at build time when building the hello binary, the $ORIGIN string is used al runtime. It is read at runtime and substituted by the directory where the elf file lives. The result can be seen in the dynamic section of the hello binary, in line 125 of `readelf_hello.txt`:

```
0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
```

The $ORIGIN was preferred over an explicit LD_LIBRARY_PATH because using LD_LIBRARY_PATH requires an extra step, that is creating the environment variable.
