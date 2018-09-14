### main.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import math


n = 100
m = 100
t = 0.0 # time

program = None

def reshape(w,h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(50, w/h, 0.1, 10000.0)
    glViewport(0,0,w,h)

def createShader() :
    global program

    program = glCreateProgram()

    file = open("vertexShader", "r")
    vsSource = file.read()
    vs = glCreateShader(GL_VERTEX_SHADER);
    glShaderSource(vs, vsSource);
    glCompileShader(vs);
    glAttachShader(program, vs)


    file = open("fragmentShader", "r")
    fsSource = file.read()
    fs = glCreateShader(GL_FRAGMENT_SHADER);
    glShaderSource(fs, fsSource);
    glCompileShader(fs);
    glAttachShader(program, fs)

    glLinkProgram(program)



def disp() :
    global n, m, t, program

    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(1,1,1, 0.5,0,0.5, 0,1,0)

    glUseProgram(program)

    # we must pass time information to vertex shader here
    loc = glGetUniformLocation(program, "time")
    glUniform1f(loc, t)

    glBegin(GL_POINTS)
    for i in range(0,n) :
        for j in range(0,m) :
            x, z = float(i)/n, float(j)/m
            glVertex3f(x, 0, z)

    t += 0.1
    glEnd()

    glUseProgram(0)

    glFlush()


def main() :
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE|GLUT_DEPTH|GLUT_RGB)
    glutInitWindowSize(512,512)
    glutInitWindowPosition(512,0)
    glutCreateWindow(b"Test Window")

    # initialization
    glClearColor(0, 0.0, 0.0, 0)

    createShader()

    # register callbacks
    glutDisplayFunc(disp)
    glutIdleFunc(disp)
    glutReshapeFunc(reshape)

    # enter main infinite-loop
    glutMainLoop()


if __name__ == "__main__" :
    main()
```

### vertexShader
``` C

uniform float time;

void main() {

    gl_Vertex.y = 0.2 * sin(time*(gl_Vertex.x*gl_Vertex.z));

    gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;
}


```


### fragmentShader
``` C

void main (void)
{
   gl_FragColor = vec4(0.0, 1.0, 0.0, 1.0);
}
```