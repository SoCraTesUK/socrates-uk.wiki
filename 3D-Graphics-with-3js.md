### Initial tutorial to create a cube:
https://threejs.org/docs/index.html#manual/en/introduction/Creating-a-scene

### Lighting - change your cube's material, then add some lights:
`const material = new THREE.MeshPhongMaterial( { color: 0x00ff00 } );`

`var light = new THREE.AmbientLight( 0x404040 ); // soft white light`

`scene.add( light );`

`var directionalLight = new THREE.DirectionalLight( 0xffffff, 0.5 );`
`scene.add( directionalLight );`

### Camera Movement
`phase += 0.05;`
`camera.position.y = 2 + Math.sin(phase);`

### Adding a texture to your cube
https://videlais.com/2017/01/13/learning-three-js-part-3-loading-and-using-textures/
