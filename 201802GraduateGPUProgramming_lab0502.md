#### main.py
``` python
import wx # requires wxPython package
from wx import glcanvas
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *
from PIL import Image

import numpy as np
import random as rnd
import math

import Light
import Shader


def loadImage(imageFileName) :
    img = Image.open(imageFileName)
    img_data = np.array(list(img.getdata()), np.uint8)
    return img.size[0], img.size[1], img_data



class MyFrame(wx.Frame):
    def __init__(self):
        self.size = (1280, 720)
        wx.Frame.__init__(self, None, title="wx frame", size=self.size,
                          style=wx.DEFAULT_FRAME_STYLE ^ wx.RESIZE_BORDER)
        self.panel = MyPanel(self)


class MyPanel(wx.Panel):
    def __init__(self, parent):
        wx.Panel.__init__(self, parent)
        self.canvas = OpenGLCanvas(self)

        self.shaderButton = wx.Button(self, wx.ID_ANY, "Shader On/Off",
                                      pos=(1030, 20), size=(200, 40), style=0)
        self.shaderLabel = wx.StaticText(self, -1, pos=(1030, 60), style=wx.ALIGN_CENTER)
        self.shaderLabel.SetLabel("currently the shader is off")
        self.Bind(wx.EVT_BUTTON, self.OnShaderButton, self.shaderButton)

    def OnShaderButton(self, event):
        if self.canvas.bDrawWithShader == True:
            self.canvas.bDrawWithShader = False
            self.shaderLabel.SetLabel("currently the shader is off")
        else:
            self.canvas.bDrawWithShader = True
            self.shaderLabel.SetLabel("currently the shader is on")


class OpenGLCanvas(glcanvas.GLCanvas):
    def __init__(self, parent):
        self.initialized = False
        self.bDrawWithShader = False
        self.shader = None
        self.size = (1024, 720)
        self.aspect_ratio = 1
        glcanvas.GLCanvas.__init__(self, parent, -1, size=self.size)
        self.context = glcanvas.GLContext(self)
        self.SetCurrent(self.context)
        self.Bind(wx.EVT_PAINT, self.OnDraw)
        self.Bind(wx.EVT_IDLE, self.OnIdle)

    def InitGL(self):
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        self.aspect_ratio = float(self.size[0]) / self.size[1]
        glOrtho(-self.aspect_ratio, self.aspect_ratio, -1, 1, -1, 1)
        glViewport(0, 0, self.size[0], self.size[1])
        glEnable(GL_DEPTH_TEST)
        self.shader = Shader.Shader("vertex.vs", "laplacian")

        self.imgW, self.imgH, myImage = loadImage("baboon.png")
        print("image loaded (w,h) = ", self.imgW, self.imgH)

        glTexImage2D(
            GL_TEXTURE_2D, 0, GL_RGB, self.imgW, self.imgH, 0,
            GL_RGB, GL_UNSIGNED_BYTE, myImage)

        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_NEAREST)
        glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER,GL_NEAREST)
        glEnable(GL_TEXTURE_2D)

    def OnDraw(self, event):
        # clear color and depth buffers
        if not self.initialized:
            self.InitGL()
            self.initialized = True
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

        # position viewers
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()

        if self.bDrawWithShader:
            self.shader.begin()
            loc = glGetUniformLocation(self.shader.program, "myTexture")
            glUniform1i(loc, 0)
            loc = glGetUniformLocation(self.shader.program, "imgW")
            glUniform1i(loc, self.imgW)
            loc = glGetUniformLocation(self.shader.program, "imgH")
            glUniform1i(loc, self.imgH)

        glBegin(GL_QUADS)
        glTexCoord2fv([0, 0])
        glVertex2fv([-1,  1])

        glTexCoord2fv([0, 1])
        glVertex2fv([-1, -1])

        glTexCoord2fv([1, 1])
        glVertex2fv([1,-1])

        glTexCoord2fv([1, 0])
        glVertex2fv([1, 1])
        glEnd()

        self.shader.end()

        self.SwapBuffers()

    def OnIdle(self, event):
        self.Refresh()


def main():
    app = wx.App()
    frame = MyFrame()

    frame.Show()
    app.MainLoop()


if __name__ == "__main__":
    main()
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

#### vertex.vs
```
void main() {
    gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;
    gl_TexCoord[0] = gl_MultiTexCoord0;
}
```


#### laplacian
```
uniform sampler2D myTexture;
uniform int imgW, imgH;

float offset[9];
float filter[9];


void prepare33OffsetMatrix(void) {
    float s = 1.0/float(imgW);
    float t = 1.0/float(imgH);

    offset[0] = vec2(-s,-t);
    offset[1] = vec2( 0,-t);
    offset[2] = vec2( s,-t);
    offset[3] = vec2(-s,0);
    offset[4] = vec2( 0,0);
    offset[5] = vec2( s,0);
    offset[6] = vec2(-s,t);
    offset[7] = vec2( 0,t);
    offset[8] = vec2( s,t);
    filter[0] = -1.0;
    filter[1] = -1.0;
    filter[2] = -1.0;
    filter[3] = -1.0;
    filter[4] =  8.0;
    filter[5] = -1.0;
    filter[6] = -1.0;
    filter[7] = -1.0;
    filter[8] = -1.0;
}


void main() {

    prepare33OffsetMatrix();
    vec4 col = vec4(0.0);
    for(int i=0; i<9; i++) {
        col += texture2D(myTexture, gl_TexCoord[0].xy + offset[i]) * filter[i];
    }
    gl_FragColor = 1.0 - vec4(col.r, col.r, col.r, 1.0);
}
```

#### smooth.fs
```
uniform sampler2D myTexture;
uniform int imgW, imgH;


vec2 offset[9];
float filter[9];


void prepare33OffsetMatrix(void) {

    float s = 1.0/float(imgW);
    float t = 1.0/float(imgH);

    offset[0] = vec2(-s,-t);
    offset[1] = vec2( 0,-t);
    offset[2] = vec2( s,-t);
    offset[3] = vec2(-s,0);
    offset[4] = vec2( 0,0);
    offset[5] = vec2( s,0);
    offset[6] = vec2(-s,t);
    offset[7] = vec2( 0,t);
    offset[8] = vec2( s,t);

    filter[0] = -1.0;
    filter[1] = -1.0;
    filter[2] = -1.0;
    filter[3] = -1.0;
    filter[4] =  8.0;
    filter[5] = -1.0;
    filter[6] = -1.0;
    filter[7] = -1.0;
    filter[8] = -1.0;
}


void main() {

    prepare33OffsetMatrix();
    vec4 col = vec4(0.0);
    for(int i=0; i<9; i++) {
        col += texture2D(myTexture, gl_TexCoord[0].xy + offset[i]) * filter[i];
    }
    gl_FragColor = vec4(col.r, col.r, col.r, 1.0);
}
```