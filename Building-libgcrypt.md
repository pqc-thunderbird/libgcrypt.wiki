# Development

## Branches

* dilithium
  * updated by dilithium_avx2
* kyber
  * updated by kyber-avx2
* sphincsplus
  * updated by sphincsplus_avx2
* kmac
* (pqc-common) (not used any more)

## Coding Guidlines

The coding guidelines applying to libgcrypt can be found at `gnupg/doc/HACKING` (gnupg repo).

# Building the library
```
git clone https://dev.gnupg.org/source/libgcrypt.git
git clone https://dev.gnupg.org/source/libgpg-error.git
``` 

use `autogen.sh` or `configure` to configure both libraries

building libgpg-error:
``` 
./configure --enable-maintainer-mode --prefix=/opt/libgpg-error --enable-install-gpg-error-config
``` 

to build libgcrypt, we need to provide the path to libgpg-error as follows
``` 
./configure --enable-maintainer-mode --with-libgpg-error-prefix=/opt/libgpg-error

``` 

## Build debug version
```
./configure --enable-maintainer-mode --with-libgpg-error-prefix=/opt/libgpg-error --disable-optimization WITH_DEBUG=yes
``` 

## Adding source files

For kyber the additions described in the following subsection where made to add source files for compilation. Most importantly, note that it is not sufficient to run `./configure` after build system files have been updated. Before, also
```
./autogen.sh
``` 
has to be run to ensure the generation of a new `Makefile.in`. (In case of doubt delete `Makefile.in` manually beforehand.)

The following scripts can be used for this purpose:

`thorough_clean.sh`:
```
#!/bin/bash
set -e
make clean
find . -name "Makefile.in" | xargs -n1 rm
```

`full_rebuild.sh`:
```
#!/bin/bash
set -e
./thorough_clean.sh
./autogen.sh
./configure --with-libgpg-error-prefix=/opt/libgpg-error --disable-optimization WITH_DEBUG=yes
make -j8
```

### file `configure.ac`

```
LIST_MEMBER(kyber, $enabled_pubkey_ciphers)
AM_CONDITIONAL(USE_KYBER, [test "$found" = "1"])
if test "$found" = "1" ; then
  GCRYPT_PUBKEY_CIPHERS="$GCRYPT_PUBKEY_CIPHERS kyber.lo kyber-common.lo kyber_indcpa.lo kyber_ntt.lo kyber_poly.lo kyber_polyvec.lo kyber_randombytes.lo kyber_symmetric.lo kyber_reduce.lo kyber_fips202.lo kyber_cbd.lo kyber_aes256.ctr.lo"
   AC_DEFINE(USE_KYBER, 1, [Defined if this module should be included])
```

### file `configure`
``` 
name=kyber
list=$enabled_pubkey_ciphers
found=0

for n in $list; do
  if test "x$name" = "x$n"; then
    found=1
  fi
done

 if test "$found" = "1"; then
  USE_KYBER_TRUE=
  USE_KYBER_FALSE='#'
else
  USE_KYBER_TRUE='#'
  USE_KYBER_FALSE=
fi

if test "$found" = "1" ; then
   GCRYPT_PUBKEY_CIPHERS="$GCRYPT_PUBKEY_CIPHERS kyber.lo kyber-common.lo kyber_indcpa.lo kyber_ntt.lo kyber_poly.lo kyber_polyvec.lo kyber_randombytes.lo kyber_symmetric.lo  kyber_reduce.lo kyber_fips202.lo kyber_cbd.lo kyber_aes256.ctr.lo"

$as_echo "#define USE_KYBER 1" >>confdefs.h

fi
```

### File `tests/Makefile.am`

In this file new test binaries have to be registered.

### Exporting Symbols

In order for newly defined symbols to be visible for client applications, they have to be registered in 

* src/libgcrypt.def (Windows)
* src/libgcrypt.vers (Unix?)

## Troubleshooting

problem when building libcrypt:

```
for file in gcrypt.texi ; do \
              ./yat2m -I . --release "Libgcrypt 1.11.0" --source "Libgcrypt" --store \
          `test -f '$file' || echo './'`$file ; done
yat2m: can't open include file './version.texi': No such file or directory
make[3]: *** [Makefile:933: yat2m-stamp] Fehler 1
```

This can be fixed by running 
```
touch doc/version.texi
```
and then again `make`. Maybe it is the problem described [here](https://lists.gnupg.org/pipermail/gnupg-devel/2018-April/033612.html)

# Further reading

* see older notes at https://github.com/pqc-thunderbird/libgcrypt/issues/1
