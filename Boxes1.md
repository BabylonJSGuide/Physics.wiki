# Boxes

This uses only rigid bodies.

## Differences between BJS and Ammo Worlds

### Meshes

Meshes in BJS tend to be built from the center using half the given parameter sizes so that the dimensions are as given. For example a box with sides 2, 4 and 6 will have its sides 1, 2 and 3 from the center and its height, width and depth will be 2, 4 and 6.

Meshes in Ammo tend to be built from the center using the parameter sizes so that the dimensions are twice those of the sizes. For example a box with sides 2, 4 and 6 will have its sides 2, 4 and 6 from the center and its height, width and depth will be 4, 8 and 12.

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
