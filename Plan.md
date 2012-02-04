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