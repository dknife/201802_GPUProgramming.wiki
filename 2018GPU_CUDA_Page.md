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
