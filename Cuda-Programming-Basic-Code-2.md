
### ParticleSystem.py

``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import pycuda.driver as cuda
import pycuda.autoinit
from pycuda.compiler import SourceModule

import numpy as np


class ParticleSystem :
    def __init__(self, nParticles):

        self.nParticles = nParticles;

        self.colors = np.zeros(shape=(self.nParticles*3,), dtype=np.float32)  # single precision
        self.loc = np.zeros(shape=(self.nParticles*3,), dtype=np.float32)
        self.vel = np.zeros(shape=(self.nParticles*3,), dtype=np.float32)
        self.maxP = np.array([nParticles], dtype=np.int32)

        self.loc_gpu = cuda.mem_alloc(self.loc.size * self.loc.dtype.itemsize)
        self.vel_gpu = cuda.mem_alloc(self.vel.size * self.vel.dtype.itemsize)
        self.maxP_gpu = cuda.mem_alloc(self.maxP.size * self.maxP.dtype.itemsize)

        self.mod = SourceModule("""
""")


        self.initParticles()



    def initParticles(self) :
        self.loc = np.zeros(shape=(self.nParticles * 3,), dtype=np.float32)
        self.vel = np.zeros(shape=(self.nParticles * 3,), dtype=np.float32)
        for i in range(self.nParticles) :
            self.loc[i*3:i*3+3] = [0, np.random.rand(1)*0.25+0.25, 0] #[0.1 * (np.random.rand(1) - 0.5), 0.5, 0.1 * (np.random.rand(1) - 0.5)]
            self.vel[i*3:i*3+3] = [(np.random.rand(1) - 0.5), -0.5, (np.random.rand(1) - 0.5)]
            self.colors[i*3:i*3+3] = [0.5*(np.random.rand(1)+1.0), 0.5*np.random.rand(1), 0.5*(np.random.rand(1)+1.0)]

    def update(self):
        dt = 0.01
        for i in range(self.nParticles):
            self.loc[i*3:i*3+3] += self.vel[i*3:i*3+3] * dt


    def show(self):


        self.update()

        glDisable(GL_LIGHTING)
        glDisable(GL_TEXTURE_2D)
        glColor3f(0,1,0)
        glPointSize(5)
        glEnableClientState(GL_VERTEX_ARRAY)
        glVertexPointer(3, GL_FLOAT, 0, self.loc)
        glEnableClientState(GL_COLOR_ARRAY)
        glColorPointer(3, GL_FLOAT, 0, self.colors)
        glDrawArrays(GL_POINTS, 0, self.nParticles)
        glEnable(GL_LIGHTING)
        glEnable(GL_TEXTURE_2D)

```