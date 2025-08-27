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
   2. Configure (add arguments at behind if needed)
   ``` bash
   ./configure
   ```
   3. Compile
   ```
   make clean; make -j; make install
   ```

2. `cmake`
   1. Go to hypre directory
   ```
   cd hypre
   ```
   2. 
   ```
   mkdir build; cd build
   ```
   3. 
   ```
   cmake ../src
   ```
   4. 
   ```
   cmake --build ./
   ```
   5. 
   ```
   cmake --install ./
   ```

## References
1. [Hypre GitHub](https://github.com/hypre-space/hypre)
2. [Hypre Document](https://hypre.readthedocs.io/en/latest/index.html)