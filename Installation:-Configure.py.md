This page shows how to use the Python script `configure.py` to tailor the `Makefile`
for your simulation and machine. The script supports both Python2 and Python3.
- [User Guide](#user-guide)
  - [Simulation options](#simulation-options)
  - [Running the script](#running-the-script)

# User Guide
## Simulation options
The following commands list all available [[simulation options|Installation:-Simulation-Options]].

```bash
python configure.py -h    # show a short help message
python configure.py -lh   # show a detailed help message

```

## Running the script
Run the following command to generate a new `Makefile`.

```bash
python configure.py --machine=your_configuration_file [--your_arguments]
```

For example, the following command sets the compiler, flags, and library paths
based on `gamer/configs/pleiades.config`, uses `FFTW2`, and enables both gravity and GPU.

``` bash
python configure.py --machine=pleiades --fftw=FFTW2 --gravity=true --gpu=true
```

An example script `generate_make.sh` can be found in each test problem folder,
e.g., `example/test_problem/Hydro/AcousticWave/generate_make.sh`.