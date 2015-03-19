<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8"/><meta name="exporter-version" content="Evernote Mac 5.5.1 (402628)"/><meta name="altitude" content="1593"/><meta name="author" content="beastmasterbrett"/><meta name="created" content="2015-03-17 23:22:27 +0000"/><meta name="latitude" content="39.77236812847301"/><meta name="longitude" content="-104.9821845396543"/><meta name="updated" content="2015-03-19 04:20:13 +0000"/><title>THREEJS4 Materials</title></head><body style="word-wrap: break-word; -webkit-nbsp-mode: space; -webkit-line-break: after-white-space;">
The material is like the skin of the object, which defines what the outside of a geometry looks like. For example, a skin defines whether a geometry is metallic-looking, transparent, or shown as a wireframe. 
<div><br/></div>
<div>——— Basic Mesh types —————</div>
<div><b>MeshBasicMaterial:</b> The basic material that you can use to give your geometries a simple color or show the wireframe of your geometries.</div>
<div><b>MeshDepthMaterial:</b> A material that uses the distance from the camera to determine how to color your mesh. </div>
<div><b>MeshNormalMaterial:</b> A simple material that bases the color of a face on its normal vector.</div>
<div><b>MeshFaceMaterial:</b> A container that allows you to specify a unique material for each face of the geometry.</div>
<div><b>MeshLambertMaterial:</b> A material that takes lighting into effect and is used to create dull, non-shiny looking objects.</div>
<div><b>MeshPhongMaterial:</b> A material that also takes lighting into effect and can be used to create shiny objects.</div>
<div><b>ShaderMaterial:</b> This material allows you to specify your own shader programs to directly control how vertices are positioned and pixels are colored.</div>
<div><b>LineBasicMaterial:</b> A material that can be used on the THREE.Line geometry to create colored lines.</div>
<div><b>LineDashedMaterial:</b> This is the same as LineBasicMaterial,<b> </b>but this one also allows you to create a dash effect.</div>
<div><br/></div>
<div><b><u>Common Material Properties</u></b></div>
<div><u>Basic properties</u> — These are the properties that you’ll use most often. With these properties you can, for instance, control the opacity of the object, whether it is visible or how it is referenced (by the ID or custom name).</div>
<div><u>blending properties</u> — Every object has a set of blending properties. These properies define how the object is combined with its background.</div>
<div><u>Advanced Properties</u> — There are a number of advanced properties that control how the low-level WebGL-context renders objects. In most cases you won’t need to mess with these properties.</div>
<div><b>Basic properties</b></div>
<div><u>ID:</u> This is used to identify a material, and is assigned when you create a material.</div>
<div><u>name:</u> You can assign a name to a material with this property.</div>
<div><u>opacity:</u> It defines how transparent an object is. Use this together with a transparent property. The range of this property is from 0 to 1.</div>
<div><u>transparent:</u> If set to true, the Three.js library will render this object with the set opacity. if false, the object won’t be transparent; just more lightly colored.</div>
<div><u>overdraw</u>: When you use the THREE.CanvasRenderer object, the polygons will rendered a bit bigger. Set this to true when you see gaps while using this renderer.</div>
<div><u>visible:</u> defines whether this material is visible. If you set this to false, you won’t be able to see the object in the scene.</div>
<div><u>side:</u> With this property you can define to which side of the geometry a material is applied. The default is THREE.FrontSide, which applies the material to the front (outside) of an object. You can also set this to THREE.BackSide, which applies the material to the back (inside) or THREE.DoubleSide, which applies it to both sides.</div>
<div><u>needsUpdate:</u> For some updates to the material, you need to tell the Three.js library that the material has changed. If this property is set to true, Three.js will update its cache with the new material properties. </div>
<div><b>Blending Properties</b> - for each material you can set a number of blending properties.</div>
<div><u>blending:</u> It determines how the material on this object blends with the background. The normal mode is NormalBlending, which only shows the top layer.</div>
<div><u>blendsrc:</u> Besides using the standard blending modes, you can also create custom blend modes by setting the blendsrc, blenddst, and blendequation properties. This property defines how the object (the source) is blended into the background (the destination). The default, SrcAlphaFactor, uses the alpha (transparency) channel for blending.</div>
<div><u>blenddst:</u> This property defines how the background (the destination) is used in blending and defaults to OneMinusSrcAlphaFactor, which means that it also uses the alpha channel of the source for blending but as value uses 1- (alpha channel of the source).</div>
<div><u>blendequation:</u> This defines how the blendsrc and blenddst values are used. The default is to add the two color values by using the AddEquation property. With these three properties, you can create your own custom blend modes.</div>
<div><br/></div>
<div><u>Those last few are mostly used internally and control the specifics of how WebGL is used to render the scene</u></div>
<div><u><br/></u></div>
<div><b>Advanced Properties —</b> These are primarily how WebGL works internally and so won’t go into detail</div>
<div><u>depthTest:</u> This is an advanced WebGL property. With this property you can enable or disable the GL_DEPTH_TESTparameter. This parameter controls whether the depth of a pixel is used to determine a new pixel’s value. Normally you wouldn’t need to change this. More info can be found in the openGL specification .</div>
<div><u>depthWrite:</u> This is another internal property. It can be used to determine where this material affects the WebGL depth buffer. When you will use an object for a 2D overlay (for example, a hub), you should set this property to false, Usually, though, you shouldn’t need to change this property. </div>
<div><u>polygonOffset, polygonOffsetFactor, and polygonOffsetUnits:</u> With these properties you can control the POLYGON_OFFSET_FILL WebGL feature. It is normally not needed. For an explanation of what this does, you can look at the OpenGL specification.</div>
<div><u>alphaTest:</u> This property can be set to a specific value (from 0 to 1). Whenever a pixel has an alpha value smaller than this value, it won’t be drawn.</div>
<div><br/></div>
<div><b><u>MeshBasicMaterial  — for simple surfaces</u></b></div>
<div>The MeshBasicMaterial is a very simple material that doesn’t take lighting into account. Meshes with this material are rendered as simple flat polygons, and you’ve also got the option to show the geometry’s wireframe.</div>
<div><br/></div>
<div><i>In addition to common properties listed about MeshBasicMaterial also has </i></div>
<div><u>color:</u> This sets the color of the material.</div>
<div><u>wireframe</u>: This property renders the material as a wireframe. It is great for debugging purposes.</div>
<div><u>wireFrameLineWidth</u>:If you enable the wireframe, this property will define the width of the wires from the wireframe.</div>
<div><u>wireframeLinecap:</u> This property defines how the end of a line between two vertices will look in the wireframe mode. Possible values are butt, round, and square. The default is round. In practice, the results from changing this property are very difficult to see. This property isn’t supported by the WebGLRenderer object.</div>
<div><u>wireframeLinejoin</u>: This defines how the line joins are visualized. Possible values are round, bevel, and miter. Default is round. If you look very closely you can see this in the example using a low opacity and a very large wireframeLinewidth. This property isn’t supported by the WebGLRenderer object.</div>
<div><u>shading:</u> This property defines how shading is applied. Possible values are THREE.SmoothShading and THREE.FlatShading. This property isnt enabled in the example for this material. For an example, look at the section on the MeshNormalMaterial.</div>
<div><u>vertexColors:</u> You can define individual colors to be applied to each vertex with this property. It doesn’t work on the CanvasRenderer, but works on the WebGLRenderer. For an example, look at the section on the LineBasicMaterial, where we will use this property to color the various parts of a line.</div>
<div><u>fog:</u> This defines whether this material is affected by the global fog settings. It is not shown in action, but if set to false the global fog property doesn’t affect how the object is rendered.</div>
<div><br/></div>
<div>* Something to note about geometries and meshes in regards to side : Usually a mesh is only applied to the outside of a geometry, so normally rotating a plane for example will have it appear to have disappeared since the other side is not shown. This is fixed by setting the side property to double.</div>
<div><br/></div>
<div><b><u>MeshDepthMaterial — for depth-based coloring</u></b></div>
<div>With this material, object looks isn’t defined by the lights or a specific material property; it is defined by the distance from the object to the camera. You can combine this with other materials to easily create fading effects.</div>
<div><br/></div>
<div>This material only has the following two properties:</div>
<div><u>wireframe:</u> This defines whether to show the wireframe..</div>
<div><u>wireframeLineWidth:</u> This defines the width of the wireframe.</div>
<div><br/></div>
<div>This material is easy to use because it doesn’t really take any inputs/properties. It reacts with the near and far properties of the camera to determine how fast the color is faded in and out of the “field of view”. Also, you cannot set the color of the mesh, it is all determined by the default properties on the material (see combining materials to control this).</div>
<div><br/></div>
<div><br/></div>
<div><b><u>Combining Materials</u></b></div>
<div> Combining materials is how a lot of more sophisticated materials and effects are achieved. For now, a simple example of combining materials is adding a color to a MeshDepthMaterial. The following code is used to achieve this:</div>
<div><br/></div>
<div>———————————————————————————————————————</div>
<div>var cubeMaterial = new THREE.MeshDepthMaterial();</div>
<div>var colorMaterial = new THREE.MeshBasicMaterial({color: 0x00ff0ff, transparent: true, blending: THREE.MultiplyBlending})</div>
<div>var cube = new THREE.SceneUtils.crateMultiMaterialObject(cubeGeometry, [colorMaterial, cubeMaterial]);</div>
<div>cube.children[1].scale.set(0.99, 0.99, 0.99);</div>
<div>———————————————————————————————————————</div>
<div><br/></div>
<div>This gets green cubes now with the same fade out effect. Shading from the MeshDepthMaterial object and the color from the MeshBasicMaterial object. </div>
<div><br/></div>
<div><i>Note</i> that the transparent property on the MeshBasicMaterial has to be set to true for the system to render the blending effect (otherwise it just renders the MeshBasicMaterial over the DepthMaterial and you only get the basicMaterial aspects). </div>
<div><br/></div>
<div><i>Another useful note:</i> The blending property has threes check to see how the green MeshBasicMaterial should interact with the background, and the background in this case is the cube rendered with the MeshDepthMaterial. </div>
<div><br/></div>
<div><i>THREE.MultiplyBlending</i> multiplies the foreground color with the background color and gives you the desired effect. </div>
<div><i><br/></i></div>
<div>Last line is very important, because when using createMultiMaterialObject() function is that the geometry gets copied, and two exactly the same meshes are returned in a group. without the last line a <i>flickering effect</i> is seen because they are rendered directly on top of each other. <i> </i></div>
<div><br/></div>
<div><b><u>MeshNormalMaterial — for normal-based colors</u></b></div>
<div><br/></div>
<div>This type of material sets the color based on the direction of the normal to each surface of the object relative to the scene. So in the pic below you can see that each different face of the sphere has a different color, and as the sphere spins, the colors stay in place (don’t move with the sphere aka change faces). </div>
<div><br/></div>
<div><span><img src="THREEJS4%20Materials.resources/Screenshot%202015-03-18%2009.42.41.png" height="1105" width="1117"/></span><br/></div>
<div><br/></div>
<div><br/></div>
<div><span><img src="THREEJS4%20Materials.resources/Screenshot%202015-03-18%2009.44.34.png" height="1199" width="1010"/></span><br/></div>
<div><span><br/></span></div>
<div><u>Drawing the normal arrows</u></div>
<div>—————————————————————————————————————————</div>
<div>for (var f = 0, f1 = sphere.geometry.faces.length; f &lt; f1; f++) {</div>
<div>  var face = sphere.geomtry.faces[ f ];</div>
<div>  var arrow = new THREE.ArrowHelper(face.normal, face.centroid, 2, 0x3333FF);</div>
<div>  sphere.add(arrow);</div>
<div>}</div>
<div>—————————————————————————————————————————</div>
<div>-adds arrows of length 2 with color 1x333FF</div>
<div><br/></div>
<div>Other properties available to the MeshNormalMaterial are:</div>
<div><u>wireframe</u>: This property defines whether to show the wireframe.</div>
<div><u>wireframeLineWidth</u>: This defines the width of the wireframe</div>
<div><u>shading</u>: The is used to configure shading: flat shading with the THREE.flatShading or smooth shading with the THREE.SmoothShading object.</div>
<div><br/></div>
<div><i>Note on shading property:</i> Using THREE.FlatShading object, each face will be rendered as it is, or you can use the THREE.SmoothShading object which smoothens out the faces of the object.</div>
<div><br/></div>
<div><br/></div>
<div><b><u>MeshFaceMaterial — for assigning a material to each face</u></b></div>
<div><b><u><br/></u></b></div>
<div>MeshFaceMaterial isn’t really like other materials, but more of a container of the other materials. It allows you to assign a different material to each face of the geometry.</div>
<div><br/></div>
<div><i>Example:</i></div>
<div><i><br/></i></div>
<div>—————————————————————————————————————————</div>
<div>var matArray = []</div>
<div>matArray.push(new THREE.MeshBasicMaterial({color: 0x009e60}));</div>
<div>matArray.push(new THREE.MeshBasicMaterial({color: 0x0051ba}));</div>
<div>matArray.push(new THREE.MeshBasicMaterial({color: 0xffd500}));</div>
<div>matArray.push(new THREE.MeshBasicMaterial({color: 0xff5800}));</div>
<div>matArray.push(new THREE.MeshBasicMaterial({color: 0xC41E3A}));</div>
<div>matArray.push(new THREE.MeshBasicMaterial({color: 0xffffff}))</div>
<div>var faceMaterial = new THREE.MeshFaceMaterial(materialArray);</div>
<div>var cubeGeom = newTHREE.CubeGeometry(3, 3, 3);</div>
<div>var cube = new THREE.Mesh(cubeGeom, faceMaterial);</div>
<div>—————————————————————————————————————————</div>
<div><br/></div>
<div><br/></div>
<div>☟☟<b><u>More advanced-ish Materials</u></b>☟☟</div>
<div><br/></div>
<div><b><u>MeshLambertMaterial — for dull, non-shiny surfaces</u></b></div>
<div><b><u><br/></u></b></div>
<div>MeshLambertMaterial creates dull-looking, non-shiny surfaces. It is a very easy-to-use material that responds to the lighting sources in the scene. </div>
<div><br/></div>
<div>* It has the following properties that we have already seen: <i>color, opacity, shading, blending, depth test, depthWrite, wireframe, wireFrameLinewidth, wireframeLinecap, wireframeLinejoin, vertexColors,</i> and <i>fog. </i></div>
<div><i><br/></i></div>
<div><i>MeshLambertMaterial specific properties</i></div>
<div><i><u>ambient</u>: This is the ambient color of the material. It works together with the AmbientLight source that we saw in the previous chapter. This color is multiplied with the color provided by the AmbientLight source. Defaults to white.</i></div>
<div><i><u>emissive:</u> This is the color that the material emits. It doesn’t really act as a light source, but it is a solid color that is unaffected by the other lighting. Defaults to black. </i></div>
<div><i><br/></i></div>
<div><i>example: </i></div>
<div>—————————————————————————————————————————<i><br/></i></div>
<div>var meshMaterial = new THREE.MeshLambertMaterial({color: 0x7777ff});</div>
<div>—————————————————————————————————————————</div>
<div><br/></div>
<div><b><u>MeshPhongMaterial — for shiny objects</u></b></div>
<div><b><u><br/></u></b></div>
<div>With this material you can create a material that is shiny. Properties are pretty much the same a MeshLambertMaterial: <i>color, opacity, shading, blending, depthTest, depthWrite, wireframe, wireframeLinewidth, wireframeLinecap, wireframeLinejoin,</i> and <i>vertexColors.</i></div>
<div><br/></div>
<div>More interesting MeshPhongMaterial specific properties:</div>
<div><u>ambient:</u> This is the ambient color of the material. It works together with the AmbientLight source that we saw in the previous chapter. This color is multiplied with the color provided by the AmbientLight source. Defaults to white.</div>
<div><u>emissive:</u> This is the color that the material emits. It doesn’t really act as a light source, but it is a solid color that is unaffected by the other lighting. defaults to black.</div>
<div><u>specular:</u> This property defines how shiny the material is and with what color it shines. if this is set to the same color as the color property, you will get a more metallic-looking material. If this is set to grey, the material will become more plastic-looking.</div>
<div><u>shininess</u>: This property defines how shiny the specular highlight is. The default value for the shininess property is 30.</div>
<div><br/></div>
<div>Init-ing MeshPhongMaterial is same as we have seen ☟</div>
<div>—————————————————————————————————————————</div>
<div>var meshMaterial = THREE.MeshPhongMaterial({color: 0x7777ff});</div>
<div>—————————————————————————————————————————</div>
<div><br/></div>
<div><br/></div>
<div><b><u>ShaderMaterial — more advanced — create your own shaders</u></b></div>
<div><b><u><br/></u></b></div>
<div>The THREE.ShaderMaterial is one of the most versatile and complex materials available in the Three.js library. With it you can pass in your own custom shaders that are directly run in the WebGL context. </div>
<div><br/></div>
<div>A shader is what confers the Three.js JavaScript objects into pixels on the screen. Custom shaders will be later on in detail, this will just be covering basics.</div>
<div><br/></div>
<div><i>properties</i>:</div>
<div><br/></div>
<div><u>wireframe</u>: This property renders the material as a wireframe. It is great for debugging.</div>
<div><u>wireframeLinewidth:</u> If you enable the wireframe property. this property defines the width of the wires from the wireframe.</div>
<div><u>shading:</u> This defines how shading is applied. The possible values are THREE.SmoothShading and THREE.FlatShading. This property its enabled in the example for this material. For an example, look at the section on the MeshNormalMaterial. </div>
<div><u>vertexColors:</u> You can define individual colors to be applied to each vertex with this property. This property doesn’t work on the CanvasRenderer, but it works on the WebGLRenderer. For an example, look at the LineBasicMaterial example, where we will use this property to color the various parts of a line. </div>
<div><u>fog:</u> This defines whether the material is affected by the global fog settings. It is not shown in action, but if set to false the global fog property that we saw in chapter 2, doesnt affect how this object is rendered.</div>
<div><br/></div>
<div><i>ShaderMaterial specific properties:</i></div>
<div><u>fragmentShader:</u> This shader defines the color of each pixel that is passed in.</div>
<div><u>vertexShader:</u> This shader allows you to change the position of each vertex that is passed in. </div>
<div><u>uniforms</u>: This allows you to send information to your shader. The same information is sent to each vertex and fragment.</div>
<div><u>defines:</u> The value of this property is converted to #define code in the vertexShader and fragmentShader. This property can be used to set some global variables in the shader programs.</div>
<div><u>attributes</u>: This can change between each vertex and fragment. Usually used to pass positional and normal-related data. If you want to use this, you need to provide information for all the vertices of the geometry.</div>
<div><u>lights:</u> This defines whether light data should be passed into the shaders. Defaults to false.</div>
<div><br/></div>
<div><i>Most important part of ShaderMaterial: to work with it you have to pass two different shaders:</i></div>
<div><i><br/></i></div>
<div><i>vertexShader</i>: The vertexShader is run on each vertex of the geometry. You can use this shader to transform the geometry by moving the position of the vet ices around. </div>
<div><i>fragmentShader:</i> The fragmentShader is run on each pixel of the geometry. In the vertexShader, we will return the color that should be shown for this specific pixel.</div>
<div><br/></div>
<div><b><i>note: writing shaders isn’t done in JavaScript. You have to write shaders in a C-like language called GLSL.</i></b></div>
<div><br/></div>
<div><i><u>Much more detail on vertex and fragment shaders will be covered later — check out http://glsl.heroku.com for tons of examples (its a place where people post and checkout fragment and vertex shaders to share)</u></i></div>
<div><i><u><br/></u></i></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
<div><br/></div>
</body></html>