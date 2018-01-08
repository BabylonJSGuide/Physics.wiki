# Boxes

This uses only rigid bodies.

## Differences between BJS and Ammo Worlds

### Meshes

Meshes in BJS tend to be built from the center using half the given parameter sizes so that the dimensions are as given. For example a box with sides 2, 4 and 6 will have its sides 1, 2 and 3 from the center and its height, width and depth will be 2, 4 and 6.

Meshes in Ammo tend to be built from the center using the parameter sizes so that the dimensions are twice those of the sizes. For example a box with sides 2, 4 and 6 will have its sides 2, 4 and 6 from the center and its height, width and depth will be 4, 8 and 12.

```javascript

var box = new BABYLON.MeshBuilder.CreateBox("box", {width:width, height:height, depth:depth}, scene);

var boxShape = new Ammo.btBoxShape(new Ammo.btVector3(width/2, height/2, depth/2)); // box geometry for box imposter
```

### Planes

There does not apear to be a plane (including ground) imposter. A box has to be used instead.

```javascript
var ground = new BABYLON.MeshBuilder.CreateGround("ground", {width:width, height:height}, scene);

var groundShape = new Ammo.btBoxShape(new Ammo.btVector3(width/2, shapeheight, height/2)); // box geometry for ground imposter
```
Remember that the height for the ground is in the z axis.

For the groundShape to have its top coincidental to the ground it has to be translated -shapeHeight in the y axis plus any translation of the ground mesh in the y axis.

### Handedness

BJS is a left handed system and Ammo is a right handed system so take negative z values in Ammo.

## Initialisation

The code for meshes and the rigid bodies is wrapped in

```javascript
Ammo().then(function(Ammo) {

})
```
To initialise the Physics World

```javascript
/*Initiate Physics World */
var collisionConfiguration = new Ammo.btDefaultCollisionConfiguration();
var dispatcher = new Ammo.btCollisionDispatcher(collisionConfiguration);
var overlappingPairCache = new Ammo.btDbvtBroadphase();
var solver = new Ammo.btSequentialImpulseConstraintSolver();
var dynamicsWorld = new Ammo.btDiscreteDynamicsWorld(dispatcher, overlappingPairCache, solver, collisionConfiguration);
dynamicsWorld.setGravity(new Ammo.btVector3(0, -9.8, 0));
```


### Collision Configuration

CollisionConfiguration is responsible for full, narrow, collision detection. In other words, this is where the more fine-grained and accurate collision detection code runs. You could create your own implementation, but for now boxes1 uses the built-in configuration.

```javascript
new Ammo.btDefaultCollisionConfiguration();
```

### Dispatcher

Dispatcher supports algorithms that handle ConvexConvex and ConvexConcave collision pairs

```javascript
new Ammo.btCollisionDispatcher(collisionConfiguration);
```

### Broadphase

Collision detection is done in two phases: broad and narrow. In the broad phase, the physics engine quickly eliminates objects that cannot collide. For example, it can run a quick check to using the bounding boxes of objects, eliminating those that don’t collide. It then passes only a small list of objects that can collide to the narrow phase, which is much slower, since it checks actual shapes for collision.
Bullet has several built-in implementations of the broad phase. Boxes1uses the dynamic AABB tree implementation – i.e. btDbvtBroadphase.

```javascript
new Ammo.btDbvtBroadphase();
```

### Constraint Solver

This is what causes the objects to interact properly, taking into account gravity, game logic supplied forces, collisions, and hinge constraints. It does a good job as long as you don’t push it to extremes, and is one of the bottlenecks in any high performance simulation. There are parallel versions available for some threading models.

```javascript
new Ammo.btSequentialImpulseConstraintSolver();
```

### The Dynamic World of Phsyics

Create the dynamic world of physics, passing in the configuration options created earlier.

```javascript
new Ammo.btDiscreteDynamicsWorld(dispatcher, overlappingPairCache, solver, collisionConfiguration);
```

### Gravity

Set the gravity vector for the dynamic world

```javascript
dynamicsWorld.setGravity(new Ammo.btVector3(0, -10, 0));
```

## Setting Position and Other Transformations

A **mesh** refers to a BJS shape and an **imposter** refers to the object in the dynamic ammo world that the physics is applied to.

In practice I think it is probably better to think of the imposter as the object to be manipulated in the physics world and the mesh as a visible skin. So all transformations are first done on the imposter and then the mesh made to match.

_In future I may consider using box for the imposter and boxSkin for the mesh. But as other physics plugins use box and box imposter this may be confusing._

### Transformations with Ammo

Need a transform object which is set to the identity.

```javascript
var transform = new Ammo.btTransform();
transform.setIdentity();
```

To position an imposter set its origin

```javascript
transform.setOrigin(new Ammo.btVector3(x, y, z));
```

To rotate an imposter set its rotation with a quaternion

```javascript
transform.setRotation(new BJSAMMO.btQuaternion( x, y, z, w ));
```

## Create an Imposter

The box imposter which will be added to the dynamics Ammo world is created from information on

1. mass of the imposter
2. the motion state of the imposter
3. the geometry of the imposter
4. the local inertia of the imposter

which is formed as follows

```javascript
var mass = 1;
var boxMotionState = new Ammo.btDefaultMotionState(transform); //uses transform object
var boxShape = new Ammo.btBoxShape(new Ammo.btVector3(width/2, height/2, depth/2)); // box geometry for box imposter

var localInertia = new Ammo.btVector3(0, 0, 0);  //create variable of type btVector3
boxShape.calculateLocalInertia(mass, localInertia); // calculate inertia from geometry and mass and assign to variable

var boxInfo = new Ammo.btRigidBodyConstructionInfo(mass, boxMotionState, boxShape, localInertia);
```

Then form imposter

```javascript
var boxImposter = new Ammo.btRigidBody(boxInfo);
```

and add to the dynamics world initially created

```javascript
dynamicsWorld.addRigidBody(boxImposter);
```

## Apply Imposter Transformations to Mesh

As Ammo applies physics to the objects in its world those transformation nedd to be applied to the BJS meshes.

```javascript
boxImposter.getMotionState().getWorldTransform(transform); //current transformation assigned to transform variable - must exist
var origin = transform.getOrigin();
var rotation = transform.getRotation();

box.position.x = origin.x();
box.position.y = origin.y();
box.position.z = origin.z();
var quaternion = new BABYLON.Quaternion(0, 0, 0, 0).copyFromFloats(rotation.x(), rotation.y(), rotation.z(), rotation.w())
box.rotation = quaternion.toEulerAngles(); 

//could use box.rotationquaternionQuaternion
var quaternion = new BABYLON.Quaternion(rotation.x(), rotation.y(), rotation.z(), rotation.w())
box.rotationQuaternion = quaternion;

```

## Time Steps

```javascript
dynamicsWorld.stepSimulation(deltaTime, 1);	
```	

There are in fact three possible parameters for **stepSimulation**

1. deltaTime
2. maximum sub steps - integer
3. fixed time step - defaults to 1/60

### deltaTime

It's simply the amount of time in seconds to step the simulation by. Typically you're going to be passing it the time since you last called it.
If using BJS engine.getDeltaTime() this is in milliseconds so need to pass engine.getDeltaTime()/1000.

### Fixed Time Step

Ammo maintains an internal clock, in order to keep the actual length of ticks constant. This is pivotally important for framerate independence. The third parameter is the size of that internal step which defaults to 1/60.

### Maximum Sub Steps

The second parameter is the maximum number of steps that Ammo is allowed to take each time you call it. If you pass a very large timeStep as the first parameter [say, five times the size of the  internal time step], then you must increase the number of maxSubSteps to compensate for this, otherwise your simulation is “losing” time.

How do I use this?

It's important that timeStep is always less than maxSubSteps*fixedTimeStep, otherwise you are losing time. 

Mathematically, timeStep < maxSubSteps * fixedTimeStep

When you are calculating what figures you need for your game, start by picking the maximum and minimum framerates you expect to see. For example, a maximum of 60fps, with a minimum of 12fps.

At 60fps, the timeStep I'm passing will be roughly 1/60th of a second but likely to be a little larger. So to ensure timeStep < maxSubSteps * fixedTimeStep maxSubSteps should be 2

At 12fps, the timeStep will be roughly 1/12th of a second, or 0.083. In order to meet the equation above, maxSubSteps would need to be at least 5. Every time the game spikes a little and the framerate drops lower, I'm still losing time. So run with 6 or 7. At 12fps, with 1/60th of a second per tick, you're going to be getting maybe five genuine simulation steps every tick. So overall maxSubSteps could be 7.

### BJS deltaTime

The actual deltaTime per frame for engine is 1/engine.getFps(), and the maxsubstep will be Math.ceil(60/engine.getFps());

```javascript
dynamicsWorld.stepSimulation(1/engine.getFps(), Math.ceil(60/engine.getFps()));	
```
If fps is always > 30  then

```javascript
dynamicsWorld.stepSimulation(engine.getdeltaTime()/1000, 2);	
```
is OK.