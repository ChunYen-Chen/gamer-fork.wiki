The following instructions uses `eureka` as an example.

## Download source code
``` bash
git clone https://github.com/hypre-space/hypre.git
```

## Installation
1. `./configure`
   1. Go to hypre directory
      ``` bash
      cd hypre/src
      ```

   2. Configure (add options at behind if needed)
      ``` bash
      ./configure
      ```
      [Available options](https://hypre.readthedocs.io/en/latest/ch-misc.html#build-system-options)

   3. Compile
      ```
      make clean; make -j; make install
      ```

2. `cmake`
   1. Go to hypre directory
      ```
      cd hypre
      ```

   2. Create a separate directory and go there
      ```
      mkdir build; cd build
      ```

   3. Configure (add options at behind if needed)
      ```
      cmake ../src
      ```
      [Available options](https://hypre.readthedocs.io/en/latest/ch-misc.html#build-system-options)

   4. Build
      ```
      cmake --build ./
      ```

   5. Install
      ```
      cmake --install ./
      ```
The default hypre library can be found under `hypre/src/hypre`.

## References
1. [Hypre GitHub](https://github.com/hypre-space/hypre)
2. [Hypre Document](https://hypre.readthedocs.io/en/latest/index.html)