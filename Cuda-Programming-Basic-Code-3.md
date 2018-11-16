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

import ParticleSystem

class MyFrame(wx.Frame) :
    def __init__(self):
        self.size = (1280, 720)
        wx.Frame.__init__(self, None, title = "wx frame", size = self.size,
                          style = wx.DEFAULT_FRAME_STYLE ^ wx.RESIZE_BORDER)
        self.panel = MyPanel(self)

class MyPanel(wx.Panel) :
    def __init__(self, parent):
        wx.Panel.__init__(self, parent)
        self.canvas = OpenGLCanvas(self)


        self.resetButton = wx.Button(self, wx.ID_ANY, "Reset",
                                      pos=(1130, 20), size=(100, 40), style=0)
        self.Bind(wx.EVT_BUTTON, self.OnResetButton, self.resetButton)



        self.objectRotation = wx.StaticText(self, -1, pos=(1030, 250), style=wx.ALIGN_CENTER)
        self.objectRotation.SetLabel("Object Rotatation (Y)")
        self.objectRotationSlider = wx.Slider(self, -1, pos=(1030, 280), size=(200, 50),
                                     style=wx.SL_HORIZONTAL | wx.SL_AUTOTICKS,
                                     value=0, minValue=-90, maxValue=90)

        self.zoomLabel = wx.StaticText(self, -1, pos=(1030, 350), style=wx.ALIGN_CENTER)
        self.zoomLabel.SetLabel("Zoom")
        self.zoomSlider = wx.Slider(self, -1, pos=(1030, 380), size=(200, 50),
                                              style=wx.SL_HORIZONTAL | wx.SL_AUTOTICKS,
                                              value=10, minValue=1, maxValue=20)

        self.Bind(wx.EVT_SLIDER, self.OnRotationSlider, self.objectRotationSlider)
        self.Bind(wx.EVT_SLIDER, self.OnZoomSlider, self.zoomSlider)

    def OnRotationSlider(self, event):
        val = event.GetEventObject().GetValue()
        self.canvas.objectAngle = val

    def OnZoomSlider(self, event):
        val = event.GetEventObject().GetValue()
        self.canvas.zoom = val/10.0

    def OnResetButton(self, event):
        self.canvas.particles.initParticles()

class OpenGLCanvas(glcanvas.GLCanvas):
    def __init__(self, parent) :
        self.initialized = False
        self.size = (1024,720)
        self.aspect_ratio = 1

        self.objectAngle = 0.0
        self.zoom = 1.0

        glcanvas.GLCanvas.__init__(self, parent, -1, size = self.size)
        self.context = glcanvas.GLContext(self)
        self.SetCurrent(self.context)
        self.Bind(wx.EVT_PAINT, self.OnDraw)
        self.Bind(wx.EVT_IDLE, self.OnIdle)

        self.particles = ParticleSystem.ParticleSystem(500000)

        self.InitGL()


    def InitGL(self):
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        self.aspect_ratio = float(self.size[0]) / self.size[1]
        gluPerspective(60, self.aspect_ratio, 0.1, 100.0)
        glViewport(0,0,self.size[0], self.size[1])
        glEnable(GL_DEPTH_TEST)
        glEnable(GL_LIGHTING)
        glEnable(GL_LIGHT0)
        glEnable(GL_COLOR_MATERIAL)


    def OnDraw(self, event):
        # clear color and depth buffers
        if not self.initialized :
            self.InitGL()
            self.initialized = True
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

        # position viewers
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()
        gluLookAt(0,self.zoom*0.3,self.zoom, 0, 0, 0, 0,1,0)


        glRotatef(self.objectAngle, 0,1,0)

        self.particles.sendDataToDevice()
        for i in range(5) :
            self.particles.update()
        self.particles.getDataFromDevice()
        self.particles.show()


        self.SwapBuffers()

    def OnIdle(self, event):
        self.Refresh()


def main() :
    app = wx.App()
    frame = MyFrame()
    frame.Show()
    app.MainLoop()


if __name__ == "__main__" :
    main()

```

### ParticleSystem.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import pycuda.driver as cuda
import pycuda.autoinit
from pycuda.compiler import SourceModule

import numpy as np
import Shader
import Texture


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
        
            __device__ float fracf(float x) {
                return x - floorf(x);
            }
            
            __device__ float random (float s, float t) {
                return fracf(sinf(s*12.9898 + t*78.233)*43758.5453123);
            }

            __global__ void updateParticle(float *loc, float *vel, int* maxP) 
            { 
                const int idx = threadIdx.x + blockDim.x*blockIdx.x;
                if(idx>maxP[0]) return;
                float gravity[] = {0.0, -9.8, 0.0};
                float dt = 0.003;
                
                for(int i=0;i<3;i++) {
                    vel[idx*3+i] = vel[idx*3+i] + gravity[i]*dt;
                    loc[idx*3+i] = loc[idx*3+i]+ vel[idx*3+i]*dt;
                }
                float d = sqrtf(loc[idx*3]*loc[idx*3]+loc[idx*3+1]*loc[idx*3+1]+loc[idx*3+2]*loc[idx*3+2]);
                float threshold = 0.2;    
                if (d < threshold) {
                    float pen = threshold - d;
                    float3 N = make_float3(loc[idx*3]/d,loc[idx*3+1]/d,loc[idx*3+2]/d);
                    float3 up = make_float3(pen*N.x, pen*N.y, pen*N.z);
                    loc[idx*3] = loc[idx*3]+up.x;
                    loc[idx*3+1] = loc[idx*3+1]+up.y;
                    loc[idx*3+2] = loc[idx*3+2]+up.z;
                    float velDotN = vel[idx*3]*N.x + vel[idx*3+1]*N.y + vel[idx*3+2]*N.z;
                    if(velDotN < 0) {     
                        vel[idx*3] = vel[idx*3]-1.5*velDotN*N.x;
                        vel[idx*3+1] = vel[idx*3+1]-1.5*velDotN*N.y;
                        vel[idx*3+2] = vel[idx*3+2]-1.5*velDotN*N.z;
                    }
                }
                if ( loc[idx*3]*loc[idx*3]<0.2 && loc[idx*3+2]*loc[idx*3+2] < 0.2) {
                    if(loc[idx*3+1] < 0.0) {
                        loc[idx*3+1] *= -0.5;
                        vel[idx*3+1] *= -0.5;                        
                    }
                }
                
                if(loc[idx*3+1]<-0.5) {
                    vel[idx*3] = 0.2*(random(loc[idx*3], loc[idx*3+2]) - 0.5);
                    vel[idx*3+1] = 0.2*(random(loc[idx*3]*loc[idx*3+2], loc[idx*3+2])-0.5);
                    vel[idx*3+2] = 0.2*(random(loc[idx*3+2], loc[idx*3]) - 0.5);
                    loc[idx*3] = 0.0;
                    loc[idx*3+1] = 0.5;
                    loc[idx*3+2] = 0.0;
                }
            }
            """)

        self.initParticles()



    def initParticles(self) :
        self.loc = np.zeros(shape=(self.nParticles * 3,), dtype=np.float32)
        self.vel = np.zeros(shape=(self.nParticles * 3,), dtype=np.float32)
        for i in range(self.nParticles) :
            self.loc[i*3:i*3+3] = [0, np.random.rand(1)*0.25+0.25, 0] #[0.1 * (np.random.rand(1) - 0.5), 0.5, 0.1 * (np.random.rand(1) - 0.5)]
            self.vel[i*3:i*3+3] = [(np.random.rand(1) - 0.5), -0.5, (np.random.rand(1) - 0.5)]
            self.colors[i*3:i*3+3] = [1.0, 0.5, 0.5] #np.random.rand(1), np.random.rand(1), np.random.rand(1)]

    def sendDataToDevice(self):
        cuda.memcpy_htod(self.loc_gpu, self.loc)
        cuda.memcpy_htod(self.vel_gpu, self.vel)
        cuda.memcpy_htod(self.maxP_gpu, self.maxP)

    def getDataFromDevice(self):
        cuda.memcpy_dtoh(self.loc, self.loc_gpu)
        cuda.memcpy_dtoh(self.vel, self.vel_gpu)

    def update(self):
        func = self.mod.get_function("updateParticle")
        func(self.loc_gpu, self.vel_gpu, self.maxP_gpu, block=(1024,1,1), grid=(1024,1,1))




    def show(self):

        glDepthMask(GL_FALSE)

        glPointSize(1)
        glEnableClientState(GL_VERTEX_ARRAY)
        glVertexPointer(3, GL_FLOAT, 0, self.loc)
        glEnableClientState(GL_COLOR_ARRAY)
        glColorPointer(3, GL_FLOAT, 0, self.colors)
        glDrawArrays(GL_POINTS, 0, self.nParticles)

        glDepthMask(GL_TRUE)
        glDisable(GL_BLEND)
```