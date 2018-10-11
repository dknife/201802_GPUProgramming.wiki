#### textureMapping.fs
``` c
uniform sampler2D myTexture;
varying in vec3 N;
varying in vec3 V;

void main (void)
{
    N = normalize(N);
    vec3 L = normalize(gl_LightSource[0].position.xyz - V);
    vec3 E = normalize(-V);
    vec3 R = normalize(-reflect(L,N));

    vec4 color = texture2D(myTexture, gl_TexCoord[0].xy);
    N = 2.0*(color.xyz-0.5); // range [0,1] -> [-1,1]
    //calculate Diffuse Intesity
    float Idiff = max(dot(N,L), 0.0);
    Idiff = clamp(Idiff, 0.0, 1.0);

    // calculate Specular Intesity
    vec4 Ispec = pow(max(dot(R,E),0.0),gl_FrontMaterial.shininess);
    Ispec = clamp(Ispec, 0.0, 1.0);

    // write Total Color:
    gl_FragColor = Idiff*color + Ispec*color;
}
```