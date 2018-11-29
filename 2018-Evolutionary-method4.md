### GAEngine.py
``` python
from OpenGL.GL import *
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import pycuda.driver as cuda
import pycuda.autoinit
from pycuda.compiler import SourceModule

import numpy as np


class GAEngine:
    def __init__(self, nObstacles, nGenes):
        self.nObstacles = nObstacles
        self.nGenes = nGenes

        self.obstacles = (2.0 * (np.random.rand(self.nObstacles * 2, ) - 0.5)).astype(np.float32)
        self.genes = (2.0 * (np.random.rand(self.nGenes * 2 * 3, ) - 0.5)).astype(np.float32)
        self.fitness = (np.zeros(self.nGenes, )).astype(np.float32)
        self.dataForGPU = np.array([self.nObstacles, self.nGenes], dtype=np.int32)

        self.rSeeds = np.array([1.0, 1.0], dtype=np.float32)

        self.obsGPU = cuda.mem_alloc(self.obstacles.size * self.obstacles.dtype.itemsize)
        self.geneGPU = cuda.mem_alloc(self.genes.size * self.genes.dtype.itemsize)
        self.fitGPU = cuda.mem_alloc(self.fitness.size * self.fitness.dtype.itemsize)
        self.metaData = cuda.mem_alloc(self.dataForGPU.size * self.dataForGPU.dtype.itemsize)

        self.rSeedsGPU = cuda.mem_alloc(self.rSeeds.size * self.rSeeds.dtype.itemsize)

        self.mod = SourceModule("""

                    __device__ float fracf(float x) {
                        return x - floorf(x);
                    }
                    __device__ float random (float s, float t, float *rSeed) {
                        return fracf(sinf(s*12.98123198*rSeed[0] + t*78.231233*rSeed[1])*43758.5453123);
                    }

                    __device__ float fitness(
                        float p1x, float p1y, float p2x, float p2y, float p3x, float p3y,
                        float *obs, int nObs) {

                        float ox, oy, ux, uy, vx, vy, wx, wy, pux, puy, pvx, pvy, pwx, pwy, cross1, cross2, cross3, fit;

                        ux = p2x-p1x; uy = p2y-p1y;
                        vx = p3x-p1x; vy = p3y-p1y;
                        fit = ux*vy - uy*vx;
                        if(fit<0) fit = -fit;

                        for (int i=0; i<nObs; i++) {
                            ox = obs[i*2+0];
                            oy = obs[i*2+1];
                            ux = p2x-p1x; uy=p2y-p1y;
                            pux = ox-p1x; puy=oy-p1y;
                            vx = p3x-p2x; vy=p3y-p2y;
                            pvx = ox-p2x; pvy=oy-p2y;
                            wx = p1x-p3x; wy=p1y-p3y;
                            pwx = ox-p3x; pwy=oy-p3y;
                            cross1 = ux*puy-uy*pux;
                            cross2 = vx*pvy-vy*pvx;
                            cross3 = wx*pwy-wy*pwx;
                            if( cross1 > 0 && cross2 > 0 && cross3 > 0){ fit /= 2.0; }
                            if( cross1 < 0 && cross2 < 0 && cross3 < 0){ fit /= 2.0; }
                        }

                        if(p1x > 1 || p1x < -1) { fit = 0; }
                        if(p1y > 1 || p1y < -1) { fit = 0; }
                        if(p2x > 1 || p2x < -1) { fit = 0; }
                        if(p2y > 1 || p2y < -1) { fit = 0; }
                        if(p3x > 1 || p3x < -1) { fit = 0; }
                        if(p3y > 1 || p3y < -1) { fit = 0; }

                        return fit;
                    }

                    __global__ void computeFitness(float *obs, float *gene, float *fit, int* metaData) 
                    {
                        const int idx = threadIdx.x + blockDim.x*blockIdx.x;
                        if(idx>metaData[1]) return;

                        fit[idx] = fitness(
                            gene[idx*6], gene[idx*6+1], gene[idx*6+2], gene[idx*6+3], gene[idx*6+4], gene[idx*6+5],
                            obs, metaData[0]);

                    }

                    __global__ void rearrangePopulation(float *gene, float *fit, int* metaData) 
                    {
                        const int idx = threadIdx.x + blockDim.x*blockIdx.x;
                        int nGene = metaData[1];
                        int nHalf = nGene / 2;
                        if(idx> nHalf) return;

                        int j = nGene - 1 - idx;

                        if (fit[idx] < fit[j]) {
                            for(int k=0; k<6; k++) {
                                float t = gene[idx*6+k];
                                gene[idx*6+k] = gene[j*6+k];
                                gene[j*6+k] = t;
                                t = fit[idx];
                                fit[idx] = fit[j];
                                fit[j] = t;
                            }
                        }                            
                    }
                    
                    __global__ void crossOver(float *gene, float *rSeed, int* metaData) 
                    {
                        const int idx = 2 * (threadIdx.x + blockDim.x*blockIdx.x);                        
                        int nGene = metaData[1];
                        int nHalf = nGene / 2;
                        if(idx> nHalf) return;
                        
                        int childStart = int(nGene / 2);
                        int j = idx + 1;
                        int mutRegion = int(nHalf*1.5);
                        int idx2 = idx + mutRegion;
                        float w[6] = { 
                            random(gene[idx2*6], gene[j*6+1], rSeed),
                            random(gene[idx2*6+1], gene[j*6], rSeed),
                            random(gene[j*6], gene[idx2*6+1], rSeed),
                            random(gene[idx2*6+1], gene[j*6+1], rSeed),
                            random(gene[idx2*6], gene[j*6], rSeed),
                            random(gene[j*6+1], gene[idx2*6+1], rSeed)
                            };

                        int childIdx = childStart + int(idx/2);
                        for(int i=0; i<6; i++) {                            
                            gene[childIdx*6 + i] = (1.0-w[i])*gene[idx*6+i] + w[i]*gene[j*6+i];
                        }  
                    }
                    
                    __global__ void mutate(float *gene, float *rSeed, int* metaData) 
                    {
                        const int idx = (threadIdx.x + blockDim.x*blockIdx.x);                        
                        int nGene = metaData[1];
                        int nQuater = int(nGene / 4);
                        if(idx> nQuater) return;
                        
                        int mutStart = int(nGene / 2) + nQuater;
                        int i = mutStart + idx;
                        
                        float mut1 = 2.0 * (random(gene[i*6], gene[i*6], rSeed) - 0.5);
                        float mut2 = 2.0 * (random(gene[i*6+1], gene[i*6], rSeed) - 0.5);
                        float mut3 = 2.0 * (random(gene[i*6], gene[i*6+1], rSeed) - 0.5);
                        
                        gene[i*6+0] = mut1 * gene[idx*6+0];
                        gene[i*6+1] = mut2 * gene[idx*6+1];
                        gene[i*6+2] = mut3 * gene[idx*6+2];
                        gene[i*6+3] = mut3 * gene[idx*6+3];
                        gene[i*6+4] = mut2 * gene[idx*6+4];
                        gene[i*6+5] = mut1 * gene[idx*6+5];
                          
                    }

                    """)
        return

    def sendDataToDevice(self):
        cuda.memcpy_htod(self.obsGPU, self.obstacles)
        cuda.memcpy_htod(self.geneGPU, self.genes)
        cuda.memcpy_htod(self.fitGPU, self.fitness)
        cuda.memcpy_htod(self.metaData, self.dataForGPU)

    def getDataFromDevice(self):
        cuda.memcpy_dtoh(self.obstacles, self.obsGPU)
        cuda.memcpy_dtoh(self.genes, self.geneGPU)
        cuda.memcpy_dtoh(self.fitness, self.fitGPU)

    def setRandomeSeed(self):
        self.rSeeds = np.array([np.random.rand(1)+1.0,np.random.rand(1)+1.0], dtype=np.float32)
        cuda.memcpy_htod(self.rSeedsGPU, self.rSeeds)

    def computeFitnessVectorGPU(self):
        func = self.mod.get_function("computeFitness")
        threadsPerBlock = int(512)
        blocks = int(self.nGenes / threadsPerBlock + 1)
        func(self.obsGPU, self.geneGPU, self.fitGPU, self.metaData, block=(threadsPerBlock, 1, 1), grid=(blocks, 1, 1))

    def rearrangePopulationGPU(self):
        nThreads = int(self.nGenes / 2)
        func = self.mod.get_function("rearrangePopulation")
        threadsPerBlock = int(512)
        blocks = int(nThreads / threadsPerBlock + 1)
        func(self.geneGPU, self.fitGPU, self.metaData, block=(threadsPerBlock, 1, 1), grid=(blocks, 1, 1))

    def crossOverGPU(self):
        self.setRandomeSeed()

        nThreads = int(self.nGenes / 4)
        func = self.mod.get_function("crossOver")
        threadsPerBlock = int(512)
        blocks = int(nThreads / threadsPerBlock + 1)
        func(self.geneGPU, self.rSeedsGPU, self.metaData, block=(threadsPerBlock, 1, 1), grid=(blocks, 1, 1))

    def mutateGPU(self):
        nThreads = int(self.nGenes / 4)
        func = self.mod.get_function("mutate")
        threadsPerBlock = int(512)
        blocks = int(nThreads / threadsPerBlock + 1)
        func(self.geneGPU, self.rSeedsGPU,  self.metaData, block=(threadsPerBlock, 1, 1), grid=(blocks, 1, 1))


    def update(self):
        self.sendDataToDevice()
        self.computeFitnessVectorGPU()
        self.rearrangePopulationGPU()
        self.crossOverGPU()
        self.mutateGPU()
        self.getDataFromDevice()

    def draw(self):


        glColor3f(0, 0, 1)
        bestFit = 0
        bestFitIdx = 0
        for i in range(self.nGenes):
            if self.fitness[i] > bestFit:
                bestFit = self.fitness[i]
                bestFitIdx = i

            glColor3f(self.fitness[i], 0.0, 1 - self.fitness[i])
            glBegin(GL_LINE_LOOP)
            gene = self.genes[i * 6:i * 6 + 6]
            glVertex2fv(gene[0:2])
            glVertex2fv(gene[2:4])
            glVertex2fv(gene[4:6])
            glEnd()

        glColor3f(0,1,0)
        glBegin(GL_LINE_LOOP)
        gene = self.genes[bestFitIdx * 6:bestFitIdx * 6 + 6]
        glVertex2fv(gene[0:2])
        glVertex2fv(gene[2:4])
        glVertex2fv(gene[4:6])
        glEnd()

        #glEnableClientState(GL_VERTEX_ARRAY)
        #glVertexPointer(3, GL_FLOAT, 0, self.genes)
        #glDrawArrays(GL_TRIANGLES, 0, 3 * self.nGenes)

        glColor3f(1, 1, 0)
        glPointSize(4)
        glBegin(GL_POINTS)
        for i in range(self.nObstacles):
            obstacle = self.obstacles[i * 2:i * 2 + 2]
            glVertex2fv(obstacle)
        glEnd()

```

### main.py
``` python
import wx # requires wxPython package
from wx import glcanvas
from OpenGL.GL import *


import GAEngine

class MyFrame(wx.Frame) :
    def __init__(self):
        self.size = (1280, 720)
        wx.Frame.__init__(self, None, title = "Genetic Algorithm", size = self.size,
                          style = wx.DEFAULT_FRAME_STYLE ^ wx.RESIZE_BORDER)
        self.panel = MyPanel(self)

class MyPanel(wx.Panel) :
    def __init__(self, parent):
        wx.Panel.__init__(self, parent)
        self.canvas = OpenGLCanvas(self)


        self.runGAButton = wx.Button(self, wx.ID_ANY, "Runn GA",
                                      pos=(1030, 20), size=(100,40), style = 0)
        self.Bind(wx.EVT_BUTTON, self.OnrunGAButton, self.runGAButton)


    def OnrunGAButton(self, event):
        self.canvas.bStart = True


class OpenGLCanvas(glcanvas.GLCanvas):
    def __init__(self, parent) :

        self.initialized = False
        self.size = (1024,720)
        self.aspect_ratio = 1
        self.bStart = False

        glcanvas.GLCanvas.__init__(self, parent, -1, size = self.size)
        self.context = glcanvas.GLContext(self)
        self.SetCurrent(self.context)
        self.Bind(wx.EVT_PAINT, self.OnDraw)
        self.Bind(wx.EVT_IDLE, self.OnIdle)

        nObstacles = 20
        nGenes = 1000

        self.gaEngine = GAEngine.GAEngine(nObstacles, nGenes)

        self.InitGL()


    def InitGL(self):
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        self.aspect_ratio = float(self.size[0]) / self.size[1]
        glOrtho(-1,1,-1,1,-1,1)
        glViewport(0,0,self.size[0], self.size[1])
        glPolygonMode(GL_FRONT_AND_BACK, GL_LINE)


    def OnDraw(self, event):
        dc = wx.PaintDC(self)
        self.SetCurrent(self.context)

        # clear color and depth buffers
        if not self.initialized :
            self.InitGL()
            self.initialized = True
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

        # position viewers
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()

        self.gaEngine.draw()

        self.SwapBuffers()

    def OnIdle(self, event):

        if self.bStart == True:
            self.gaEngine.update()

        self.Refresh()


def main() :
    app = wx.App()
    frame = MyFrame()
    frame.Show()
    app.MainLoop()


if __name__ == "__main__" :
    main()
```