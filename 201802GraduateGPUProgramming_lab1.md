### main.py

``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *
import math


time = 0
program = None

def CreateShader() :
    global program

    program = glCreateProgram()

    file = open("vertex", "r")
    vsSource = file.read()
    vs = glCreateShader(GL_VERTEX_SHADER);
    glShaderSource(vs, vsSource);
    glCompileShader(vs);
    glAttachShader(program, vs)

    file = open("fragment", "r")
    fsSource = file.read()
    fs = glCreateShader(GL_FRAGMENT_SHADER);
    glShaderSource(fs, fsSource);
    glCompileShader(fs);
    glAttachShader(program, fs)

    glLinkProgram(program)


def SetLight() :
    L_diffuse = [1,1,1] # white
    M_diffuse = [1,1,0] # yellow

    glMaterialfv(GL_FRONT, GL_DIFFUSE, M_diffuse)
    glLightfv(GL_LIGHT0, GL_DIFFUSE, L_diffuse)



def display() :
    global time, program

    L_position = [2, 3, 5, 1]

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 1.0, 0.1, 100)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    L_position[0] = 3.8*math.sin(time)
    time += 0.001
    glLightfv(GL_LIGHT0, GL_POSITION, L_position)


    glTranslatef(0,0,-4)

    glUseProgram(program)

    glutSolidSphere(1.0, 20, 20)

    glUseProgram(0)

    glFlush()



def main() :
    glutInit(sys.argv)

    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(512, 512)
    glutInitWindowPosition(10,100)
    glutCreateWindow(b"My GL Window")

    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glEnable(GL_DEPTH_TEST)
    CreateShader()

    SetLight()

    glutDisplayFunc(display)
    glutIdleFunc(display)
    glutMainLoop()
    return


if __name__ == "__main__" :
    main()

```

### vertex
```
varying vec3 N;

void main() {
   N = normalize(gl_NormalMatrix * gl_Normal);
   gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;
}
```

### fragment
```
varying vec3 N;

void main (void)
{
   gl_FragColor = vec4(N.x, N.y, N.z, 1.0);
}
```