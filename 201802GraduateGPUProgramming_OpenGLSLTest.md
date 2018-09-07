### main.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import shader as sc

import math

# 할일
# 1. 조명을 사용하게 설정 : glEnable(GL_LIGHTING)
# 2. GL_LIGHT0~ n개의 조명 : 몇 개를 쓸 것인가? : glEnable(GL_LIGHT0)
# 3. 조명의 색을 결정 : glLightfv(GL_LIGHT0, ...)
# 4. 재질의 색을 결정 : glMaterialfv
# 5. 조명의 위치를 잡는다: glLightfv(GL_LIGHT0, POSITION...)

L_diffuse = [1.0, 1.0, 1.0, 1.0] # r, g, b, alpha
L_specular= [1.0, 1.0, 1.0, 1.0]
L_ambient = [0.1, 0.1, 0.1, 1.0]

M_shininess = [127.0]
M_diffuse = [0.0, 1.0, 0.0, 1.0]
M_specular= [1.0, 1.0, 0.0, 1.0]
M_ambient = [0.0, 0.5, 0.0, 1.0]

L_position = [1.0, 2.0, 1.0, 1.0]
time = 0

myShader = None

def reshape(w,h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(50, w/h, 0.1, 1000)
    glViewport(0,0,w,h)


def disp() :
    global L_position, time, myShader

    if myShader is None :
        myShader = sc.Shader()

    time += 0.001
    L_position[0] = math.sin(time)
    L_position[2] = math.cos(time)
    M_shininess[0] = math.fabs(117.0*math.sin(time))+10.0
    glMaterialfv(GL_FRONT, GL_SHININESS, M_shininess)

    # reset buffer
    glClear(GL_COLOR_BUFFER_BIT|GL_DEPTH_BUFFER_BIT)


    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(3, 3, 3, 0, 0, 0, 0, 1, 0)

    # light position
    glLightfv(GL_LIGHT0, GL_POSITION, L_position)

    myShader.begin()

    glutSolidSphere(1.0, 30,30) #Teapot(1.0)

    myShader.end();
    glFlush()


# windowing
glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE|GLUT_DEPTH|GLUT_RGB)
glutInitWindowSize(512,512)
glutInitWindowPosition(512,0)
glutCreateWindow(b"Test Window")

# initialization
glClearColor(0, 0.0, 0.0, 0)
glEnable(GL_DEPTH_TEST)
glEnable(GL_LIGHTING)
glEnable(GL_LIGHT0)
glLightfv(GL_LIGHT0, GL_DIFFUSE, L_diffuse)
glLightfv(GL_LIGHT0, GL_SPECULAR, L_specular)
glLightfv(GL_LIGHT0, GL_AMBIENT, L_ambient)

glMaterialfv(GL_FRONT, GL_DIFFUSE, M_diffuse)
glMaterialfv(GL_FRONT, GL_SPECULAR, M_specular)
glMaterialfv(GL_FRONT, GL_AMBIENT, M_ambient)
glMaterialfv(GL_FRONT, GL_SHININESS, M_shininess)


# register callbacks
glutDisplayFunc(disp)
glutIdleFunc(disp)
glutReshapeFunc(reshape)

# enter main infinite-loop
glutMainLoop()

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
        self.initShader('''

varying vec3 N;
varying vec3 v;
void main(void)  
{     
   v = vec3(gl_ModelViewMatrix * gl_Vertex);       
   N = normalize(gl_NormalMatrix * gl_Normal);
   gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;  
}
        ''',
                        '''
                
                varying vec3 N;
                varying vec3 v;    
                void main (void)  
                {  
                   vec3 L = normalize(gl_LightSource[0].position.xyz - v);   
                   vec3 E = normalize(-v); // we are in Eye Coordinates, so EyePos is (0,0,0)  
                   vec3 R = normalize(-reflect(L,N));  
                
                   //calculate Ambient Term:  
                   vec4 Iamb = gl_FrontLightProduct[0].ambient;    
                
                   //calculate Diffuse Term:  
                   vec4 Idiff = gl_FrontLightProduct[0].diffuse * max(dot(N,L), 0.0);
                   Idiff = clamp(Idiff, 0.0, 1.0);     
                
                   // calculate Specular Term:
                   vec4 Ispec = gl_FrontLightProduct[0].specular 
                                * pow(max(dot(R,E),0.0),30.3*gl_FrontMaterial.shininess);
                   Ispec = clamp(Ispec, 0.0, 1.0); 
                   // write Total Color:  
                   gl_FragColor = gl_FrontLightModelProduct.sceneColor + Iamb + Idiff + Ispec;     
                }
                        ''')

    def initShader(self, vertex_shader_source, fragment_shader_source):
        # create program
        self.program = glCreateProgram()
        print('create program')
        printOpenGLError()

        # vertex shader
        print('compile vertex shader...')
        self.vs = glCreateShader(GL_VERTEX_SHADER)
        glShaderSource(self.vs, [vertex_shader_source])
        glCompileShader(self.vs)
        glAttachShader(self.program, self.vs)
        printOpenGLError()

        # fragment shader
        print('compile fragment shader...')
        self.fs = glCreateShader(GL_FRAGMENT_SHADER)
        glShaderSource(self.fs, [fragment_shader_source])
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