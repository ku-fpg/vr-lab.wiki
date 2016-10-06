

AFrame

````
AFRAME.registerShader('hello-world-shader', {
  schema: {
    color: { type: 'vec3', default: '0.5 0.5 0.5', is: 'uniform' }
  },

  vertexShader: [
    'void main() {',
    '  gl_Position = gl_ProjectionMatrix * gl_ModelViewMatrix * gl_Vertex;',
    '}'
  ].join('\n'),

  fragmentShader: [
    'uniform vec3 color;'
    'void main() {'
    '  gl_FragColor = vec4(color, 1.0);',
    '}'
  ].join('\n')
});
````

## Links

* http://www.songho.ca/opengl/gl_projectionmatrix.html
* https://www.clicktorelease.com/blog/vertex-displacement-noise-3d-webgl-glsl-three-js
* https://github.com/Jam3/jam3-lesson-webgl-shader-intro
* https://thebookofshaders.com/
* http://patriciogonzalezvivo.com/2015/glslViewer/
* http://www.opengl-tutorial.org/beginners-tutorials/tutorial-8-basic-shading/
* http://www.codinglabs.net/article_physically_based_rendering.aspx
* https://github.com/McNopper/OpenGL/blob/master/Example32/shader/brdf.frag.glsl
* https://youtu.be/oyFFTgFcfDo
* http://www.shaderific.com/glsl-qualifiers/

## Other

Getting the underlying shaders. 

````
THREE.ShaderChunk[ 'meshphysical_vert' ]
THREE.ShaderChunk[ 'meshphysical_frag' ]
````

## Models

Bidirectional Reflectance Distribution Function
