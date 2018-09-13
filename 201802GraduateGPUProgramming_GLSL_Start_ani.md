``` python

from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math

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
    global n, m, t
    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(1,1,1, 0.5,0,0.5, 0,1,0)
    glBegin(GL_POINTS);
    for i in range(0,n) :
        for j in range(0,m) :
            x, z = float(i)/n, float(j)/m
            glVertex3f(x, 0.2 * math.sin(t*(x+z)), z)
    glEnd()
    t += 0.01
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