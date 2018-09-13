### opengl.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math
import shader

myShader = None

n = 100
m = 100
t = 0.0

def reshape(w,h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(50, w/h, 0.1, 10000.0)
    glViewport(0,0,w,h)

def disp() :
    global n, m, t, myShader

    if myShader is None :
        myShader = shader.Shader()

    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(1,1,1, 0.5,0,0.5, 0,1,0)

    myShader.begin()

    glBegin(GL_POINTS);
    for i in range(0,n) :
        for j in range(0,m) :
            x, z = float(i)/n, float(j)/m
            glVertex3f(x, 0.2 * math.sin(t*(x+z)), z)
    glEnd()
    t += 0.01

    myShader.end()

    glFlush()


def main() :
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE|GLUT_DEPTH|GLUT_RGB)
    glutInitWindowSize(512,512)
    glutInitWindowPosition(512,0)
    glutCreateWindow(b"Test Window")

    # initialization
    glClearColor(0, 0.0, 0.0, 0)


    # register callbacks
    glutDisplayFunc(disp)
    glutIdleFunc(disp)
    glutReshapeFunc(reshape)

    # enter main infinite-loop
    glutMainLoop()


if __name__ == "__main__" :
    main()
```

### shader.py
``` python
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
    def __init__(self):
        self.initShader("vertex.vs", "fragment.fs")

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

### vertex.vs
``` python
void main(void)
{
   gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;
}
```

### fragment.fs
``` python
void main (void)
{
   gl_FragColor = vec4(0.0, 1.0, 0.0, 1.0);
}
```