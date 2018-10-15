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
import Texture
import Surface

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
                                      pos=(1030, 20), size=(200,40), style = 0)
        self.shaderLabel = wx.StaticText(self, -1, pos=(1030, 60), style=wx.ALIGN_CENTER)
        self.shaderLabel.SetLabel("currently the shader is off")
        self.Bind(wx.EVT_BUTTON, self.OnShaderButton, self.shaderButton)

        self.lightLabel = wx.StaticText(self, -1, pos=(1030,150), style=wx.ALIGN_CENTER)
        self.lightLabel.SetLabel("Light")
        self.lightSlider = wx.Slider(self, -1, pos=(1030, 180), size = (200,50), style = wx.SL_HORIZONTAL|wx.SL_AUTOTICKS,
                                     value=0, minValue=-20, maxValue=20)

        self.objectRotation = wx.StaticText(self, -1, pos=(1030, 250), style=wx.ALIGN_CENTER)
        self.objectRotation.SetLabel("Object Rotatation (Y)")
        self.objectRotationSlider = wx.Slider(self, -1, pos=(1030, 280), size=(200, 50),
                                     style=wx.SL_HORIZONTAL | wx.SL_AUTOTICKS,
                                     value=0, minValue=-90, maxValue=90)

        self.Bind(wx.EVT_SLIDER, self.OnLightSlider, self.lightSlider)
        self.Bind(wx.EVT_SLIDER, self.OnRotationSlider, self.objectRotationSlider)

    def OnLightSlider(self, event):
        val = event.GetEventObject().GetValue()
        self.canvas.lightX = val / float(10)

    def OnRotationSlider(self, event):
        val = event.GetEventObject().GetValue()
        self.canvas.objectAngle = val

    def OnShaderButton(self, event):
        if self.canvas.bDrawWithShader == True :
            self.canvas.bDrawWithShader = False
            self.shaderLabel.SetLabel("currently the shader is off")
        else :
            self.canvas.bDrawWithShader = True
            self.shaderLabel.SetLabel("currently the shader is on")

class OpenGLCanvas(glcanvas.GLCanvas):
    def __init__(self, parent) :
        self.initialized = False
        self.bDrawWithShader = False
        self.shader = None
        self.size = (1024,720)
        self.aspect_ratio = 1
        self.lightX = 0.0
        self.objectAngle = 0.0
        glcanvas.GLCanvas.__init__(self, parent, -1, size = self.size)
        self.context = glcanvas.GLContext(self)
        self.SetCurrent(self.context)
        self.Bind(wx.EVT_PAINT, self.OnDraw)
        self.Bind(wx.EVT_IDLE, self.OnIdle)
        self.light = Light.Light()
        self.light.setLight()
        self.light.setMaterial()

        self.light.turnOn()

        self.texture = Texture.Texture("normal.png")
        attrib_list = ["Tangent", "Binormal"]
        self.shader = Shader.Shader("textureMapping.vs", "textureMapping.fs", attrib_list)

        self.surface = Surface.Surface(50,50)
        self.surface.resetVerts()
        self.surface.computeTangentSpace()

        self.InitGL()


    def InitGL(self):
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        self.aspect_ratio = float(self.size[0]) / self.size[1]
        gluPerspective(60, self.aspect_ratio, 0.1, 100.0)
        glViewport(0,0,self.size[0], self.size[1])
        glEnable(GL_DEPTH_TEST)

        self.texture.startTexture()

    def OnDraw(self, event):
        # clear color and depth buffers
        if not self.initialized :
            self.InitGL()
            self.initialized = True
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

        # position viewers
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()
        gluLookAt(0,1,1, 0, 0, 0, 0,1,0)
        self.light.setLightPoisition(self.lightX, 0.5, 0)
        glDisable(GL_LIGHTING)
        glPointSize(10)
        glColor3f(1, 0, 0)
        glBegin(GL_POINTS)
        glVertex3f(self.lightX, 0.5, 0)
        glEnd()
        glEnable(GL_LIGHTING)

        glRotatef(self.objectAngle, 0,1,0)
        #self.objectAngle+=0.1;


        if self.bDrawWithShader :
            self.shader.begin()
            loc = glGetUniformLocation(self.shader.program, "myTexture")
            glUniform1i(loc, 0)
            glVertexAttribPointer(10, 3, GL_FLOAT, GL_FALSE, 0, self.surface.tangent)
            glEnableVertexAttribArray(10)
            glVertexAttribPointer(11, 3, GL_FLOAT, GL_FALSE, 0, self.surface.binorm)
            glEnableVertexAttribArray(11)

        else : self.surface.drawTangentSpace()

        self.surface.drawSurface()

        self.shader.end()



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

#### Surface.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *
import numpy as np
import math

class Surface :
    def __init__(self, nW, nH):
        self.nParticles = nW*nH
        self.nW, self.nH = nW, nH
        self.verts = np.zeros(shape=(self.nParticles, 3), dtype = np.float32)
        self.norms = np.zeros(shape=(self.nParticles, 3), dtype = np.float32)
        #########################
        self.tangent= np.zeros(shape=(self.nParticles, 3), dtype = np.float32)
        self.binorm = np.zeros(shape=(self.nParticles, 3), dtype = np.float32)
        #########################
        self.tex = np.zeros(shape=(self.nParticles, 2), dtype=np.float32)
        self.triIdx = np.zeros(shape=((self.nW-1)*(self.nH-1)*2, 3), dtype=np.int32)


    def resetVerts(self):
        for i in range(0, self.nW) :
            for j in range(0, self.nH) :
                x = self.verts[j * self.nW + i, 0] = float(i) / (self.nW-1) - 0.5
                z = self.verts[j * self.nW + i, 2] = float(j) / (self.nH - 1) - 0.5
                #self.verts[j * self.nW + i, 1] = rnd.randint(0,100)/5000.0 + 0.05*math.sin(20.5*(x*z+z+x))
                self.verts[j * self.nW + i, 1] = 0.05 * math.sin(20.5 * (x * z + z + x))
                self.tex[j * self.nW + i, 0] = float(i) / (self.nW - 1)
                self.tex[j * self.nW + i, 1] = 1.0 - float(j) / (self.nH - 1)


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

    def computeTangentSpace(self):
        for v in range(0, self.nW*self.nH) :
            self.norms[v] = np.array([0.,0.,0.])
            self.binorm[v] = np.array([0.,0.,0.])
            self.tangent[v] = np.array([0.,0.,0.])

        for tri in range(0, len(self.triIdx)) :
            p1, p2, p3 = self.triIdx[tri][0], self.triIdx[tri][1], self.triIdx[tri][2]
            u1, v1 = self.tex[p1][0], self.tex[p1][1]
            u2, v2 = self.tex[p2][0], self.tex[p2][1]
            u3, v3 = self.tex[p3][0], self.tex[p3][1]
            x21 = self.verts[p2] - self.verts[p1]
            x31 = self.verts[p3] - self.verts[p1]
            v31, v21 = v3-v1, v2-v1
            u31, u21 = u3-u1, u2-u1
            T =  ( v31*x21 - v21*x31 ) / (u21*v31-v21*u31)
            B =  ( u31*x21 - u21*x31 ) / (v21*u31-u21*v31)
            #T = T / np.linalg.norm(T)
            #B = B / np.linalg.norm(B)

            self.tangent[p1] += T
            self.tangent[p2] += T
            self.tangent[p3] += T
            self.binorm[p1] += B
            self.binorm[p2] += B
            self.binorm[p3] += B
            N = np.cross(T,B)
            self.norms[p1] += N
            self.norms[p2] += N
            self.norms[p3] += N

        for v in range(0, self.nW*self.nH) :
            l = np.linalg.norm(self.norms[v])
            self.norms[v] /= l
            l = np.linalg.norm(self.tangent[v])
            self.tangent[v] /= l
            l = np.linalg.norm(self.binorm[v])
            self.binorm[v] /= l

    def drawSurface(self):
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glEnableClientState(GL_VERTEX_ARRAY)
        glNormalPointer(GL_FLOAT, 0, self.norms)
        glEnableClientState(GL_NORMAL_ARRAY)
        glTexCoordPointer(2, GL_FLOAT, 0, self.tex)
        glEnableClientState(GL_TEXTURE_COORD_ARRAY)
        #glDrawArrays(GL_POINTS, 0, self.nParticles)
        glDrawElements(GL_TRIANGLES, (self.nW-1)*(self.nH-1)*2*3, GL_UNSIGNED_INT, self.triIdx)

    def drawTangentSpace(self):
        glLineWidth(3)
        glDisable(GL_LIGHTING)
        for v in range(0, self.nW*self.nH) :
            glBegin(GL_LINES)
            glColor3f(1, 0, 0)
            glVertex3fv(self.verts[v])
            glVertex3fv(self.verts[v] + 0.05 * self.tangent[v])
            glColor3f(0, 1, 0)
            glVertex3fv(self.verts[v])
            glVertex3fv(self.verts[v] + 0.05 * self.binorm[v])
            glColor3f(0,0,1)
            glVertex3fv(self.verts[v])
            glVertex3fv(self.verts[v]+0.05*self.norms[v])
            glEnd()
        glEnable(GL_LIGHTING)
```

#### Texture.py
``` python
from PIL import Image
import numpy as np
from OpenGL.GL import *


class Texture:
    def __init__(self, imageName):
        self.img = Image.open(imageName)
        self.img_data = np.array(list(self.img.getdata()), np.uint8)
        self.W = self.img.size[0]
        self.H = self.img.size[1]

        glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, self.W, self.H, 0, GL_RGB, GL_UNSIGNED_BYTE, self.img_data)


    def startTexture(self):
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR)
        glEnable(GL_TEXTURE_2D)

    def stopTexture(self):
        glDisable(GL_TEXTURE_2D)
```

#### textureMapping.vs
``` c
attribute vec3 Tangent;
attribute vec3 Binormal;

varying vec3 T;
varying vec3 B;
varying vec3 N;
varying vec3 V;

void main() {
   T = normalize(gl_NormalMatrix * Tangent);
   B = normalize(gl_NormalMatrix * Binormal);
   N = normalize(gl_NormalMatrix * gl_Normal);

   V = vec3(gl_ModelViewMatrix * gl_Vertex);
   gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;
   gl_TexCoord[0] = gl_MultiTexCoord0;
}
```

#### textureMapping.fs
``` c
uniform sampler2D myTexture;

varying vec3 T;
varying vec3 B;
varying vec3 N;
varying vec3 V;

void main (void)
{


    vec3 Nmap = 2.0 *(texture2D(myTexture, gl_TexCoord[0].xy).xyz -0.5 );
    vec3 Ltemp = normalize(gl_LightSource[0].position.xyz - V);

    vec3 L = vec3(dot(T,Ltemp), dot(B,Ltemp), dot(N,Ltemp));
    vec3 N = Nmap;
    vec3 E = normalize(-V);
    E = vec3(dot(T,E), dot(B,E), dot(N,E));
    vec3 R = normalize(-reflect(L,N));

    //calculate Diffuse Intesity
    float Idiff = max(dot(N,L), 0.0);
    Idiff = clamp(Idiff, 0.0, 1.0);

    // calculate Specular Intesity
    float Ispec = pow(max(dot(R,E),0.0),gl_FrontMaterial.shininess);
    Ispec = clamp(Ispec, 0.0, 1.0);

    vec2 alpha = vec2(12.0, 12.0);
    vec3 H = (N+L)/2.0;
    float d = alpha.x*H.x*H.x + alpha.y*H.y*H.y;
    float brdf = min( 0.5*((1.0-d)*cos(2.0*3.14*sqrt(d)) + 1.0),  1.0);

    // write Total Color:
    gl_FragColor = (0.5*Idiff+0.5*Ispec)*vec4(1.0, 0.9, 0.5, 1.0) + 0.25*brdf*vec4(1.0, 1.0, 0.5, 1.0);

}
```


#### Light.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *


class Light :
    def __init__(self):
        self.lDiffuse  = [1.0, 1.0, 1.0, 1.0]  # r, g, b, alpha
        self.lSpecular = [1.0, 1.0, 1.0, 1.0]
        self.lAmbient  = [0.1, 0.1, 0.1, 1.0]

        self.mShininess = [64.0]
        self.mDiffuse  = [1.0, 1.0, 1.0, 1.0]
        self.mSpecular = [1.0, 1.0, 1.0, 1.0]
        self.mAmbient  = [0.0, 0.0, 0.0, 1.0]

    def setLight(self):
        glLightfv(GL_LIGHT0, GL_DIFFUSE, self.lDiffuse)
        glLightfv(GL_LIGHT0, GL_SPECULAR, self.lSpecular)
        glLightfv(GL_LIGHT0, GL_AMBIENT, self.lAmbient)
    def setMaterial(self):
        glMaterialfv(GL_FRONT, GL_DIFFUSE, self.mDiffuse)
        glMaterialfv(GL_FRONT, GL_SPECULAR, self.mSpecular)
        glMaterialfv(GL_FRONT, GL_AMBIENT, self.mAmbient)
        glMaterialfv(GL_FRONT, GL_SHININESS, self.mShininess)

    def setLightPoisition(self, x,y,z,w=1.0):
        glLightfv(GL_LIGHT0, GL_POSITION, [x,y,z,w])

    def turnOn(self):
        glEnable(GL_LIGHTING)
        glEnable(GL_LIGHT0)

    def turnOff(self):
        glDisable(GL_LIGHTING)
        glDisable(GL_LIGHT0)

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
    def __init__(self, vsFileName, fsFileName, attrib_list):
        self.initShader(vsFileName, fsFileName, attrib_list)

    def initShader(self, vs_file, fs_file, attrib_list):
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

        for i in range(len(attrib_list)) :
            glBindAttribLocation(self.program, 10+i, attrib_list[i])

        print('link...')
        glLinkProgram(self.program)
        printOpenGLError()

    def begin(self):
        if glUseProgram(self.program):
            printOpenGLError()

    def end(self):
        glUseProgram(0)

```