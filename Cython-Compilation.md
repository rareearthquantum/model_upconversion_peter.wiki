Cython is a powerful tool; and like all powerful tools it is a bit fiddly until you know what's going on. Here are some notes from attempting (successfully) to compile the code on a new machine. Specifically, a brand-new Debian installation, although Ubuntu is almost certainly the same. The thunderbirds use RedHat (or rather, rocky) and so are slightly different.

# Prerequisites
Firstly, there are certain packages required: obviously `cython`, but also a c compiler, and the python headers. 

Cython [[recommends using pip,| http://docs.cython.org/en/latest/src/quickstart/install.html]] although it is just as reasonable to use use the system package. Something like `cython3` or just `cython`.

Then, the python headers: `python3-dev` on debian and ubuntu; `python-devel` on rocky. 

And the compiler: almost certainly in `build-essential` or equivalent. 

# Compilation
There is a `setup.py` script that calls `setup` and `cythonize`, that is used to build the code. Run it with something like 
```sh
python3 setup.py build
``` 
where `build` tells it to actually make the code. It is possible to issue the instruction `install` to install the code in the system locations; it isn't really necessary I think. The extensions will be built in a directory with name something like `./build/lib.linux-x86_64-3.6/` or `./build/lib.linux-x86_64-cpython-311/`with the characteristic dynamic library extension of `.so`. 

An important point to note is that checking out the code does funny things to the timestamps, so that recompilation from the `pyx` files may not happen, which means that the c compilation will also fail. Remove the `*.c` files to force recompilation if needed:
```sh
rm c_funs_*.c
```

# Use

To use these new modules, they can be copied to the working folder, or the path altered: 

```python
import sys
sys.path.append('build/lib.linux-x86_64-cpython-311/')
```
The modules are imported as any module is imported into python. For example:
```python
from c_funs_ds import rho_broad_full
``` 
The actual details of use depend on the function, naturally.
