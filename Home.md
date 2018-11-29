<h2><a href="https://github.com/dknife/dknife.github.io/wiki">강영민 홈페이지로 돌아가기</a></h2>

### 2018-2학기 동명대학교 게임공학과

### 대학원 - GPU 프로그래밍 (2018학년도 2학기)
--------------------------------

### 교재

Shader:

OpenGL 4.0 Shading Language Cookbook (https://github.com/dknife/201802_GPUProgramming/raw/master/David%20Wolff%20-%20OpenGL%204.0%20Shading%20Language%20Cookbook%20(2).pdf)

CUDA:

[[Preparation for CUDA programming|2018GPU_CUDA_Page]]




#### 실습 환경

[Python](https://www.python.org/downloads/) download and install

[PyCharm IDE](https://www.jetbrains.com/pycharm/download/#section=windows) download and install

[pyOpenGL] py -m pip install pyOpenGL

* PyCharm에서 패키지 인스톨이 안되는 경우
1. 내가 현재 바른 interpreter를 사용하는지 확인
2. PIP 버전이 낮아서 설치가 안되는 경우 존재
  > C:\ py -m pip install pyOpeGL 과 같이 명령어로 설치하면 설치 됨
  > C:\ py -m pip install --upgrade pip 로 pip를 최신 버전으로 업그레이드 가능

### GLUT : MS Windows용 freeglut 라이브러리: 

[32비트 버전 다운로드](https://github.com/dknife/201502_Graphics/raw/master/Resources/freeglut3.0_32.zip)

[64비트 버전 다운로드](https://github.com/dknife/201502_Graphics/raw/master/Resources/freeglut3.0_64.zip)

32 bit dll (freeglut.dll) >> C:\Windows\SysWoW64

64 bit dll (freeglut.dll) >> C:\Windows\System32


### Talk Schedule 

Talk 1 - Getting Started with GLSL : 김재흠

Talk 2 - A Basics of GLSL Shaders : 박성희

Talk 3 - Lighting Shading Effects and Optimization : 한명우

Talk 4 - Using Textures : 현기우

Talk 5 - Image Processing and Scree-space techniques : 이동협

Talk 6 - Using Geometry and Tessellation Shader : 김동훈

Talk 7 - Shadows : 보니 라빙히사 (Boney Labinghisa)

---

Talk 8 - Cuda Introduction : 강영민


### Labs

#### Lab 1 - OpenGL Environments

[[실습 1|201802GraduateGPUProgramming_OpenGLTest]]

[[실습 2|201802GraduateGPUProgramming_OpenGLSLTest]]



#### Lab 2 - Getting started with GLSL 

[[실습 1 - OpenGL Basics|201802GraduateGPUProgramming_GLSL_Start]]

[[실습 2 - OpenGL Animation|201802GraduateGPUProgramming_GLSL_Start_ani]]

[[실습 2-B Class Lab Result|201802GraduateGPU_Lab2_result]]


[[실습 3 - Shader|201802GraduateGPUProgramming_GLSL_Start_shaderLoading]]

[[실습 3 - drawing code|201802GraduateGPUProgramming_GLSL_Start_shaderLoading2]]

#### Lab 3 - Shader Basics

[[실습 1 - OpenGL Basics|201802GraduateGPUProgramming_lab0]]

[[실습 2 - OpenGL Shaders|201802GraduateGPUProgramming_lab1]]



#### Lab 4 - Shader Programming Test Environments

[[Lab 4-1 - Basic Code|201802GraduateGPUProgramming_lab0401]]

[[Lab 4-2 - Normals|201802GraduateGPUProgramming_lab0402]]

[[Lab 4-3 - Light|201802GraduateGPUProgramming_lab0403]]

[[Lab 4-4 - Shader Class|201802GraduateGPUProgramming_lab0404]]

[[Lab 4-5 - Shader Test Environments|201802GraduateGPUProgramming_lab0405]]

#### Lab 5 - Toon Shading and Texture Manipulation

[notes](https://github.com/dknife/201802_GPUProgramming/raw/master/GPU%20Programming%20pixel.pptx)

[[Lab 4-6 - Toon Shader|201802GraduateGPUProgramming_lab0506]]

[[Lab 5-1 - Basic Code|201802GraduateGPUProgramming_lab0501]] 

>> image download : [baboon.png](https://github.com/dknife/201802_GPUProgramming/raw/master/ExCode/Lab06_images/baboon.png)


[[Lab 5-2 - Smoothing / edge detection Code|201802GraduateGPUProgramming_lab0502]] 


#### Lab 6 - Various Texture Techniques

[[Lab 6-1 - Simple Texture on 3D Object|201802GraduateGPUProgramming_lab0601]] 

[[Lab 6-2 - Change Normals with Texture|201802GraduateGPUProgramming_lab0602]] 

>> image download : [normal.png](https://github.com/dknife/201802_GPUProgramming/raw/master/ExCode/Lab07_NormalMap/normal.png)

>> image download : [normal.jpg](https://github.com/dknife/201802_GPUProgramming/raw/master/ExCode/Lab07_NormalMap/normal.jpg)

[[Lab 6-3 - Normal Map on Curved Surface - Naive Approach|201802GraduateGPUProgramming_lab0603]] 

[[Lab 6-4 - Tangent Space on the Curved Surface - tangen space|201802GraduateGPUProgramming_lab0604]]

[[Lab 6-5 - Normal map on the Tangent Space|201802GraduateGPUProgramming_lab0605]] (This doesn't work in old api env.)

[[Lab 6-6 - Normal map on the Tangent Space|201802GraduateGPUProgramming_lab0606]] (This works in most env.)


### Lab 7 Compute Shader

[[Siggraph Notes]](https://www.khronos.org/assets/uploads/developers/library/2014-siggraph-bof/KITE-BOF_Aug14.pdf)

[[Lab 7-1 - Compute Shader Basics|201802GraduateGPUProgramming_lab0701]]

#### Lab 8 Geometry Shader

[Lab 8-1 - Geometry Shader Example ](https://github.com/dknife/201802_GPUProgramming/tree/master/ExCode/Lab11_0_GeometryShader)

#### Lab 9 - Particle System with Compute Shader

[Lab 9-1 Particles with Compute Shader](https://github.com/dknife/201802_GPUProgramming/tree/master/ExCode/Lab10_ParticleSystemClass)

[Lab 9-2 Particles with Compute and Geom Shader](https://github.com/dknife/201802_GPUProgramming/tree/master/ExCode/Lab11_GeometryShader)


#### Lab 10 - CUDA Programming with pyCuda

[[Lab 10-1 Basic Environments - CPU 버전|Cuda Programming Basic Code]]

[[Lab 10-2 Basic CUDA implementation|Cuda Programming Basic Code 2]]

[[Lab 10-3 More Particles - 1,000,000 particles|Cuda Programming Basic Code 3]]

#### Lab 11 - Evolutionary method

[GA introduction](https://github.com/dknife/201802_GPUProgramming/raw/master/Genetic-Algorithms.ppt)

[[Lab 11-1 Evolutionary method with CPU|2018 Evolutionary method with CPU]]

[[Lab 11-2 Step 2: Evolutionary method - fitness evaluation with GPU|2018 Evolutionary method2]]

[[Lab 11-3 Step 3: Evolutionary method - genes are rearranged with GPU|2018 Evolutionary method3]]

[[Lab 11-3 Step 4: Evolutionary method - genes are rearranged with GPU|2018 Evolutionary method4]]

[[Lab 11-3 Step 5: Evolutionary method - genes are rearranged with GPU|2018 Evolutionary method5]]
