# Soft2

## BJS and Softbodies

A softbody is built from the vertices of the BJS mesh. Depending on the construction of the mesh the physics can blow apart the faces of the mesh. In particular this happens to flat shaded meshes. It can also happen where there are zero area facets in a mesh such as a sphere. Applying the minimizeVertrices function deals with this in most cases. Meshes must have thee updatable option set to true.

There has to be a balance between the number of vertices in a mesh and the fps of applying the physics.

## Initialisation

In this case the initialisation is done 

1. using an Ammo object `var BJSAMMO = new Ammo()`;
2. with a function

```javascript
function initPhysics() {

	// Physics configuration

	collisionConfiguration = new BJSAMMO.btSoftBodyRigidBodyCollisionConfiguration();
	dispatcher = new BJSAMMO.btCollisionDispatcher( collisionConfiguration );
	broadphase = new BJSAMMO.btDbvtBroadphase();
	solver = new BJSAMMO.btSequentialImpulseConstraintSolver();
	softBodySolver = new BJSAMMO.btDefaultSoftBodySolver();
	physicsWorld = new BJSAMMO.btSoftRigidDynamicsWorld( dispatcher, broadphase, solver, collisionConfiguration, softBodySolver);
	physicsWorld.setGravity( new BJSAMMO.btVector3( 0, gravityConstant, 0 ) );
	physicsWorld.getWorldInfo().set_m_gravity( new BJSAMMO.btVector3( 0, gravityConstant, 0 ) );
}
```

## Softbox

The box mesh is flat shaded and each face has only two facets and 4 vertices. To create more vertices per face use the function

```javascript
var box = CreateSoftBox("sb", options, scene);
```

in addition to the usual box options there is the lineDensity option this adds the given number of vertices to each unit of length

```javascript
var options = {
    width: 2,
	height: 2,
	depth: 10,
	lineDensity: 4,
	updatable: true
};
```

In the above options the width and height of the box will be split into 8 vertices and the depth into 40 vertices. On each face these vertices are joined and a lattice of face vertices formed. Note that this methods provides a uniform density of facets per face. The resulting mesh is flatshaed and so has to be minimised.

## Positioning and other transformations.

Softbody movement depends on vertex positioning so only transformation must be on the BJS vertices not the mesh itslef. In the case of Soft2 this is done directly to set the initial positions of the box and the sphere. 

In the simple case of positions what would normally be Mesh.position = new BABYLON.Vector3(x, y, z) becomes

```javascript
var positions = mesh.getVerticesData(BABYLON.VertexBuffer.PositionKind);
				
var numVerts = positions.length/3;
for (var i = 0; i < positions.length; i += 3) {
	positions[i] += x;
	positions[i + 1] += y;
	positions[i + 2] += z;
}
mesh.updateVerticesData(BABYLON.VertexBuffer.PositionKind, positions);
```
(ROTATIONS TO DO)

At the same time reverse the z positions for the ammo geometry.

```javascript
var positions = mesh.getVerticesData(BABYLON.VertexBuffer.PositionKind);
var ammopositions = [];

var numVerts = positions.length/3;
for (var i = 0; i < positions.length; i += 3) {
	positions[i] += x;
	positions[i + 1] += y;
	positions[i + 2] += z;
	ammopositions[i] = positions[i];
	ammopositions[i + 1] = positions[i + 1];
	ammopositions[i + 2] = -1 * positions[i + 2];
}
mesh.updateVerticesData(BABYLON.VertexBuffer.PositionKind, positions);
```

This data is used to form th softbody imposter

```javascript
var indices = mesh.getIndices();
			
var volumeSoftBody = softBodyHelpers.CreateFromTriMesh(
    physicsWorld.getWorldInfo(),
    ammopositions,
    indices,
    indices.length / 3,
    true );
```

where physicsWorld is a soft and rigid body dynamics world `new BJSAMMO.btSoftRigidDynamicsWorld( dispatcher, broadphase, solver, collisionConfiguration, softBodySolver);`

## Update Mesh Positions

For each node (vertex) of the imposter its data is obtained by getting all nodes

```javascript
var nodes = imposter.get_m_nodes();
```

Reading node number j

```javascript
var node = nodes.at( j );
```

getting its position using

```javascript
var nodePos = node.get_m_x();
```

and its normal from

```javascript
var nodeNormal = node.get_m_n();
```

This data is transfrred to BJS vertexData and updated

The full process being

```javascript
var positions = mesh.getVerticesData(BABYLON.VertexBuffer.PositionKind);                     
var normals = mesh.getVerticesData(BABYLON.VertexBuffer.NormalKind);
var indices = mesh.getIndices();
var numVerts = positions.length / 3;
var nodes = imposter.get_m_nodes();
for ( var j = 0; j < numVerts; j ++ ) {

    var node = nodes.at( j );
    var nodePos = node.get_m_x();
	var x = nodePos.x();
    var y = nodePos.y();
    var z = -nodePos.z();
    var nodeNormal = node.get_m_n();
    var nx = nodeNormal.x();
    var ny = nodeNormal.y();
    var nz = -nodeNormal.z();

    positions[ 3 * j] = x;
    normals[ 3 * j ] = nx;
    positions[ 3 * j + 1 ] = y;
    normals[ 3 * j + 1  ] = ny;
    positions[ 3 * j + 2 ] = z;
    normals[ 3 * j + 2 ] = nz;
 
}
mesh.updateVerticesData(BABYLON.VertexBuffer.PositionKind, positions);
mesh.updateVerticesData(BABYLON.VertexBuffer.NormalKind, normals);
```