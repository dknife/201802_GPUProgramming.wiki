#### myShading.vs
```
varying out vec3 N;
varying out vec3 V;
void main(void)
{
   N = normalize(gl_NormalMatrix * gl_Normal);
   V = vec3(gl_ModelViewMatrix * gl_Vertex);
   gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;
}
```

#### myShading.fs
```
varying in vec3 N;
varying in vec3 V;

const float PI = 3.141592;

void main (void)
{
    N = normalize(N);
    vec3 L = normalize(gl_LightSource[0].position.xyz - V);
    vec3 E = normalize(-V);
    vec3 R = normalize(-reflect(L,N));
    vec3 H = (N+L)/2.0;
    vec2 alpha = vec2(10.0, 10.0);
    float d = alpha.x*H.x*H.x + alpha.y*H.y*H.y;
    float brdf = min( 0.5*((1.0-d)*cos(2.0*PI*sqrt(d)) + 1.0),  1.0);
    if (brdf < 0.2 ) brdf = 0.2;
    else if (brdf < 0.4 ) brdf = 0.4;
    else if (brdf < 0.6 ) brdf = 0.6;
    else if (brdf < 0.8 ) brdf = 0.8;
    else brdf = 1.0;
    if (dot(N,E) < 0.4 ) {
        gl_FragColor = vec4(0.0, 0.0, 0.0, 1.0);
    }
    else {
        gl_FragColor = brdf * vec4(1.0, 1.0, 0.0, 1.0);
    }

}
```

#### perPixel.vs
```
varying out vec3 N;
varying out vec3 V;
void main(void)
{
   N = normalize(gl_NormalMatrix * gl_Normal);
   V = vec3(gl_ModelViewMatrix * gl_Vertex);
   gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;
}
```

#### perPixel.fs
```
varying in vec3 N;
varying in vec3 V;
void main (void)
{
   N = normalize(N);
   vec3 L = normalize(gl_LightSource[0].position.xyz - V);
   vec3 E = normalize(-V);
   vec3 R = normalize(-reflect(L,N));


   //calculate Ambient Term:
   vec4 Iamb = gl_FrontLightProduct[0].ambient;

   //calculate Diffuse Term:
   vec4 Idiff = gl_FrontLightProduct[0].diffuse * max(dot(N,L), 0.0);
   Idiff = clamp(Idiff, 0.0, 1.0);

   // calculate Specular Term:
   vec4 Ispec = gl_FrontLightProduct[0].specular
                * pow(max(dot(R,E),0.0),gl_FrontMaterial.shininess);
   Ispec = clamp(Ispec, 0.0, 1.0);

   // write Total Color:
   gl_FragColor = Iamb + Idiff + Ispec;
}
```
#### vertexSimple
```
void main(void)
{
   gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;
}
```

#### fragmentSimple
```
void main (void)
{
   gl_FragColor = vec4(0.0, 1.0, 0.0, 1.0);
}
```
#### Shader.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import numpy as np
import random as rnd
import math

# coding: utf-8
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *


##############################################################################
# Shader
##############################################################################
# Checks for GL posted errors after appropriate calls
def printOpenGLError():
    err = glGetError()
    if (err != GL_NO_ERROR):
        print('GLERROR: ', gluErrorString(err))
        # sys.exit()


class Shader(object):
    def __init__(self, vsFileName, fsFileName):
        self.initShader(vsFileName, fsFileName)

    def initShader(self, vs_file, fs_file):
        fileVS = open(vs_file, "r")
        fileFS = open(fs_file, "r")

        # create program
        self.program = glCreateProgram()
        print('create program')
        printOpenGLError()

        # vertex shader
        print('compile vertex shader...')
        self.vs = glCreateShader(GL_VERTEX_SHADER)
        glShaderSource(self.vs, fileVS.read())
        glCompileShader(self.vs)
        glAttachShader(self.program, self.vs)
        printOpenGLError()

        # fragment shader
        print('compile fragment shader...')
        self.fs = glCreateShader(GL_FRAGMENT_SHADER)
        glShaderSource(self.fs, fileFS.read())
        glCompileShader(self.fs)
        glAttachShader(self.program, self.fs)
        printOpenGLError()

        print('link...')
        glLinkProgram(self.program)
        printOpenGLError()

    def begin(self):
        if glUseProgram(self.program):
            printOpenGLError()

    def end(self):
        glUseProgram(0)
```


#### Light.py
``` python
from OpenGL.GL import *

class Light :
    def __init__(self):
        self.lDiffuse  = [1.0, 1.0, 1.0, 1.0]  # r, g, b, alpha
        self.lSpecular = [1.0, 1.0, 1.0, 1.0]
        self.lAmbient  = [0.1, 0.1, 0.1, 1.0]
        self.lLocation = [1.0, 1.0, 1.0, 1.0]

        self.mShininess = [127.0]
        self.mDiffuse  = [1.0, 1.0, 1.0, 1.0]
        self.mSpecular = [1.0, 1.0, 1.0, 1.0]
        self.mAmbient  = [0.0, 0.5, 0.0, 1.0]

    def setLight(self):
        glLightfv(GL_LIGHT0, GL_DIFFUSE, self.lDiffuse)
        glLightfv(GL_LIGHT0, GL_SPECULAR, self.lSpecular)
        glLightfv(GL_LIGHT0, GL_AMBIENT, self.lAmbient)
    def setMaterial(self):
        glMaterialfv(GL_FRONT, GL_DIFFUSE, self.mDiffuse)
        glMaterialfv(GL_FRONT, GL_SPECULAR, self.mSpecular)
        glMaterialfv(GL_FRONT, GL_AMBIENT, self.mAmbient)
        glMaterialfv(GL_FRONT, GL_SHININESS, self.mShininess)

    def setLightPoisition(self):
        glLightfv(GL_LIGHT0, GL_POSITION, self.lLocation)

    def turnOn(self):
        glEnable(GL_LIGHTING)
        glEnable(GL_LIGHT0)

    def turnOff(self):
        glDisable(GL_LIGHTING)
        glDisable(GL_LIGHT0)

```

#### main.py
``` python
import wx # requires wxPython package
from wx import glcanvas
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import numpy as np
import random as rnd
import math

import Light
import Shader

class Surface :
    def __init__(self, nW, nH):
        self.nParticles = nW*nH
        self.nW, self.nH = nW, nH
        self.verts = np.zeros(shape=(self.nParticles, 3), dtype = np.float32)
        self.norms = np.zeros(shape=(self.nParticles, 3), dtype = np.float32)
        self.triIdx = np.zeros(shape=((self.nW-1)*(self.nH-1)*2, 3), dtype=np.int32)

    def resetVerts(self):
        for i in range(0, self.nW) :
            for j in range(0, self.nH) :
                x = self.verts[j * self.nW + i, 0] = float(i) / (self.nW-1) - 0.5
                z = self.verts[j * self.nW + i, 2] = float(j) / (self.nH - 1) - 0.5
                self.verts[j * self.nW + i, 1] = 0.05 * math.sin(20.5 * (x * z + z + x))


        triangleNumber = 0
        for col in range(0, self.nW-1) :
            for row in range(0, self.nH-1) :
                idx = row*self.nW + col
                self.triIdx[triangleNumber] = np.array([idx, idx+self.nW, idx+1])
                triangleNumber += 1
                self.triIdx[triangleNumber] = np.array([idx + 1, idx + self.nW, idx + self.nW + 1])
                triangleNumber += 1
        self.computeNormals()

    def computeNormals(self):
        for v in range(0, self.nW*self.nH) :
            self.norms[v] = np.array([0.,0.,0.])
        for tri in range(0, len(self.triIdx)) :
            i, j, k = self.triIdx[tri][0], self.triIdx[tri][1], self.triIdx[tri][2]
            vji = self.verts[j] - self.verts[i]
            vki = self.verts[k] - self.verts[i]
            vjiXvki = np.cross(vji, vki)
            self.norms[i] += vjiXvki
            self.norms[j] += vjiXvki
            self.norms[k] += vjiXvki
        for v in range(0, self.nW*self.nH) :
            l = np.linalg.norm(self.norms[v])
            self.norms[v] /= l

    def drawSurface(self):
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glEnableClientState(GL_VERTEX_ARRAY)
        glNormalPointer(GL_FLOAT, 0, self.norms)
        glEnableClientState(GL_NORMAL_ARRAY)
        #glDrawArrays(GL_POINTS, 0, self.nParticles)
        glDrawElements(GL_TRIANGLES, (self.nW-1)*(self.nH-1)*2*3, GL_UNSIGNED_INT, self.triIdx)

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

        self.shaderButton = wx.Button(self, wx.ID_ANY, "Shader On/Off",
                                      pos=(1030, 20), size=(200, 40), style=0)
        self.Bind(wx.EVT_BUTTON, self.OnShaderButton, self.shaderButton)
        self.shaderLabel = wx.StaticText(self, -1, pos=(1030, 60), style=wx.ALIGN_CENTER)
        self.shaderLabel.SetLabel("currently the shader is off")

    def OnShaderButton(self, event):
        if self.canvas.bDrawWithShader == False :
            self.canvas.bDrawWithShader = True
            self.shaderLabel.SetLabel("currently the shader is ON")
        else:
            self.canvas.bDrawWithShader = False
            self.shaderLabel.SetLabel("currently the shader is off")

class OpenGLCanvas(glcanvas.GLCanvas):
    def __init__(self, parent) :
        self.initialized = False
        self.bDrawWithShader = False
        self.size = (1024,720)
        self.aspect_ratio = 1
        self.angle = 0.0
        glcanvas.GLCanvas.__init__(self, parent, -1, size = self.size)
        self.context = glcanvas.GLContext(self)
        self.SetCurrent(self.context)
        self.Bind(wx.EVT_PAINT, self.OnDraw)
        self.Bind(wx.EVT_IDLE, self.OnIdle)
        self.mySurface = Surface(50,50)
        self.light = Light.Light()
        self.light.setLight()
        self.light.setMaterial()
        self.myShader = Shader.Shader("myShading.vs", "myShading.fs")

        self.light.turnOn()
        self.InitGL()

    def InitGL(self):
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        self.aspect_ratio = float(self.size[0]) / self.size[1]
        gluPerspective(60, self.aspect_ratio, 0.1, 100.0)
        glViewport(0,0,self.size[0], self.size[1])
        self.mySurface.resetVerts()
        glEnable(GL_DEPTH_TEST)

    def OnDraw(self, event):
        # clear color and depth buffers
        if not self.initialized :
            self.InitGL()
            self.initialized = True
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

        # position viewers
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()
        gluLookAt(1,1,1, 0, 0, 0, 0,1,0)
        self.light.setLightPoisition()


        glRotatef(self.angle, 0,1,0)

        if self.bDrawWithShader is True :
            self.myShader.begin()

        self.mySurface.drawSurface()

        self.myShader.end()

        self.SwapBuffers()

    def OnIdle(self, event):
        self.angle += 1.0
        self.Refresh()


def main() :
    app = wx.App()
    frame = MyFrame()
    frame.Show()
    app.MainLoop()


if __name__ == "__main__" :
    main()
```