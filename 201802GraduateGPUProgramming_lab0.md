``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *
import math


time = 0

def SetLight() :
    L_diffuse = [1,1,1] # white
    M_diffuse = [1,1,0] # yellow

    glMaterialfv(GL_FRONT, GL_DIFFUSE, M_diffuse)
    glLightfv(GL_LIGHT0, GL_DIFFUSE, L_diffuse)



def display() :
    global time
    L_position = [2, 3, -2, 1]

    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 1.0, 0.1, 100)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    L_position[0] = 3.8*math.sin(time)
    time += 0.01

    glLightfv(GL_LIGHT0, GL_POSITION, L_position)

    glTranslatef(0,0,-5)

    glutSolidSphere(1.0, 10, 10)

    glFlush()



def main() :
    glutInit(sys.argv)

    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB)
    glutInitWindowSize(512, 512)
    glutInitWindowPosition(10,100)
    glutCreateWindow(b"My GL Window")

    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)

    SetLight()

    glutDisplayFunc(display)
    glutIdleFunc(display)
    glutMainLoop()
    return


if __name__ == "__main__" :
    main()

```