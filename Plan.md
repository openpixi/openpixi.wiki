This is our general plan:

* Create a Java client that can display a number of points.
* Add velocity and acceleration. Test with simple acceleration example.
* Calculate current and charge density.
* Solve Maxwell's equations.
* Act resulting force on particles.

Suggested class structure
-------------------------
This is a suggestion for separating the code into logical units:

    org.openpixi.math
                     .vector2d  // contains classes Vector, Matrix, ...
                     .vector3d
                     .fft
    org.openpixi.physics
                        .pic2d  // contains classes Particle, ...
                        .pic3d
    org.openpixi.ui    // user interface

### Classes
#### Option 1
This is a possible structure for particles:

    class Vector {
        double x, y, z;  // coordinates
    }

    class Particle {
        Vector x;  // position
        Vector v;  // velocity
        Vector a;  // acceleration (necessary?)
        double q;  // charge
        double m;  // mass
    }

#### Option 2
Maybe it is better to get rid of a separate Vector class, and have a flat hierarchy.
Also, float may be good enough for our purposes, and uses less memory and may be faster.

    class Particle {
        float x, y, z;  // position
        float vx, vy, vz;  // velocity
        float ax, ay, az;  // acceleration (necessary?)
        float q;  // charge
        float m;  // mass
    }

#### Option 3
Still for each Particle we need to store an object, which
[may be expensive](http://stackoverflow.com/questions/258120/what-is-the-memory-consumption-of-an-object-in-java).
One could have most particles in memory if they are stored in a single array:

    class ParticleType {
        float[] p;  // all particle data of same type (see below)
        float q;  // charge
        float m;  // mass
    }

p contains all positions, velocities, and accelerations for a particle type (e.g. electrons or positrons) in a single array. 

    float[] p;   // all particle data of same type
        // p[0] = particle 1, x
        // p[1] = particle 1, y
        // p[2] = particle 1, z
        // p[3] = particle 1, vx
        // p[4] = particle 1, vy
        // p[5] = particle 1, vz
        // p[6] = particle 1, ax
        // p[7] = particle 1, ay
        // p[8] = particle 1, az
        // p[9] = particle 2, x
        // p[10] = particle 2, y
        // p[11] = particle 2, z
        // ...

Disadvantage: Code is more complicated to read and to maintain.

Probably Option 2 is the best compromise?
