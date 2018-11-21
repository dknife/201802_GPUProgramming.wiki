### GAEngine.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import numpy as np

class GAEngine :
    def __init__(self, nObstacles, nGenes):
        self.nObstacles = nObstacles
        self.nGenes = nGenes

        self.obstacles = 2.0 * (np.random.rand(self.nObstacles * 2, ) - 0.5)
        self.genes = 2.0*(np.random.rand(self.nGenes * 2 * 3,)-0.5)
        self.fitness = np.zeros(self.nGenes, )
        return

    def computeFitness(self, gene, obstacles):
        v1 = gene[0:2]
        v2 = gene[2:4]
        v3 = gene[4:6]
        u = v2-v1
        v = v3-v1
        fit = np.linalg.norm(np.cross(u,v))

        for i in range(self.nObstacles) :
            obstacle = self.obstacles[i * 2:i * 2 + 2]
            u, pu = v2-v1, obstacle-v1
            v, pv = v3-v2, obstacle-v2
            w, pw = v1-v3, obstacle-v3
            cross1 = np.cross(u, pu)
            cross2 = np.cross(v, pv)
            cross3 = np.cross(w, pw)
            if cross1 > 0 and cross2 > 0 and cross3 > 0: fit /= 2.0
            if cross1 < 0 and cross2 < 0 and cross3 < 0: fit /= 2.0

        if v1[0] > 1 or v1[0] < -1 : fit = 0
        if v1[1] > 1 or v1[1] < -1: fit = 0
        if v2[0] > 1 or v2[0] < -1 : fit = 0
        if v2[1] > 1 or v2[1] < -1: fit = 0
        if v3[0] > 1 or v3[0] < -1 : fit = 0
        if v3[1] > 1 or v3[1] < -1: fit = 0

        return fit


    def computeFitnessVector(self):
        for i in range(self.nGenes) :
            gene = self.genes[i*6:i*6+6]
            self.fitness[i] = self.computeFitness(gene, self.obstacles)

    def rearrangePopulation(self):
        for i in range(int(self.nGenes/2)) :
            j = self.nGenes-1-i
            if self.fitness[i] < self.fitness[j] :
                g1 = np.copy(self.genes[i * 6:i * 6 + 6])
                g2 = np.copy(self.genes[j * 6:j * 6 + 6])
                self.genes[i * 6:i * 6 + 6] = g2
                self.genes[j * 6:j * 6 + 6] = g1

    def crossOver(self):
        childStart = int(self.nGenes/2)

        for i in range(0,childStart,2) :
            j = i+1
            g1 = np.copy(self.genes[i * 6:i * 6 + 6])
            g2 = np.copy(self.genes[j * 6:j * 6 + 6])
            w = np.random.rand(3)
            child = np.copy(g1)
            child[0:2] = (1 - w[0]) * g1[0:2] + w[2] * g2[0:2]
            child[2:4] = (1 - w[1]) * g1[2:4] + w[1] * g2[2:4]
            child[4:6] = (1 - w[2]) * g1[4:6] + w[0] * g2[4:6]
            childIdx = childStart + int(i/2)
            self.genes[ childIdx * 6:childIdx * 6 + 6] = child

        for i in range(int(childStart*1.5), self.nGenes, 1) :
            mut = 2.0*(np.random.rand(3,)-0.5)
            self.genes[i * 6    :i * 6 + 2] *= mut[0]
            self.genes[i * 6 + 2:i * 6 + 4] *= mut[1]
            self.genes[i * 6 + 4:i * 6 + 6] *= mut[2]



    def update(self):
        self.computeFitnessVector()
        self.rearrangePopulation()
        self.crossOver()

    def draw(self):

        glColor3f(1,0,0)
        glPointSize(4)
        glBegin(GL_POINTS)
        for i in range(self.nObstacles) :
            obstacle = self.obstacles[i*2:i*2+2]
            glVertex2fv(obstacle)
        glEnd()

        glColor3f(0,0,1)
        for i in range(self.nGenes) :
            glColor3f(self.fitness[i], 0.0, 1-self.fitness[i])
            glBegin(GL_LINE_LOOP)
            gene = self.genes[i*6:i*6+6]
            glVertex2fv(gene[0:2])
            glVertex2fv(gene[2:4])
            glVertex2fv(gene[4:6])
            glEnd()
```

### main.py
``` python
import wx # requires wxPython package
from wx import glcanvas
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import numpy as np
import random as rnd
import math
from ctypes import sizeof, c_float, c_void_p, c_uint, string_at

import Light
import Shader
import Texture
import Surface

import ParticleSystem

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


        self.runGAButton = wx.Button(self, wx.ID_ANY, "run GA",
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
        nGenes = 50

        self.gaEngine = GAEngine.GAEngine(nObstacles, nGenes)

        self.InitGL()


    def InitGL(self):
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        self.aspect_ratio = float(self.size[0]) / self.size[1]
        glOrtho(-1,1,-1,1,-1,1)
        glViewport(0,0,self.size[0], self.size[1])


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