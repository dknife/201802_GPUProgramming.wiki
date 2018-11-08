### download

### CUDA 

#### You must have cuda installed on your system (cuda 8, 9 were tested)

#### install

1. Download and install Visual Studio 2015 (pyCuda requires Visual Studio 14.0 = 2015)
```
https://go.microsoft.com/fwlink/?LinkId=532606&clcid=0x409
```
>> [[click here to install VS 14.0]](https://go.microsoft.com/fwlink/?LinkId=532606&clcid=0x409)

2. Visual Studio 14.0\VC++\bin\cl.exe should be included in the "Path" environment variable

3. Check whether your python interpreter is 64bit

4. Install pyCuda

```
% py - m pip install pycuda==2018.1.1
```
otherwise, you can add the package within pyCharm IDE

#### if you have pip problem

```
1. upgrade your pip version

% py -m pip install --upgrade pip

% py -m pip install numpy

% py -m pip install pycuda--2018.1.1

```

### test code
``` python
# Sample source code from the Tutorial Introduction in the documentation.

import pycuda.driver as cuda
import pycuda.autoinit
from pycuda.compiler import SourceModule

import numpy
a = numpy.random.randn(50,50)

a = a.astype(numpy.float32)

a_gpu = cuda.mem_alloc(a.size * a.dtype.itemsize)

cuda.memcpy_htod(a_gpu, a)

mod = SourceModule("""
    __global__ void doublify(float *a)
    {
      int idx = threadIdx.x + threadIdx.y*8;
      a[idx] *= 2;
    }
    """)

func = mod.get_function("doublify")
func(a_gpu, block=(32,8,1))

a_doubled = numpy.empty_like(a)
cuda.memcpy_dtoh(a_doubled, a_gpu)
print("original array:")
print(a)
print("doubled with kernel:")
print(a_doubled)
```
