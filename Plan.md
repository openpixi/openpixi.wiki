This is our general plan:

* User interface
 * Create a Java client that can display a number of points. **DONE**
 * User interface with buttons and sliders **DONE**
 * [Web applet](http://www.openpixi.org) and application **DONE**
* Particles
 * Add velocity and acceleration. Test with simple acceleration example. **DONE**
 * Add constant gravity, electric, and magnetic field **DONE**
 * Add boundary **DONE**
* Fields
 * Calculate current and charge density on a grid from particles.
 * Display current on a grid using lines or arrows
 * Display electric or magnetic field on a grid using lines or arrows
 * Implement FFT
 * Solve Maxwell's equations.
* Act resulting force on particles.
* Outlook
 * Periodic boundary conditions
 * 3D version
 * Relativistic version
 * Implement Particle collisions
 * Live graphs, like energy plot or velocity distribution
 * Compare different numerical integrators
 * Test project
 * Run from command line without GUI (file format for input/output?)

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


Suggestions for further implementation
--------------------------------------
All calculations should be made in the physics and math packages. Therefore these packages must contain all initial conditions as well as a main() method for autonomous execution without the ui. To keep a consistend detachmend of these two components I suggest to make the constructor of the Particle class package visible by removing the public switch.

In the following possible classes and their interconnections are discussed, the expression "package.Class [args]" means that the constructor of this class recieves the arguments args.

physics.Particle [mass, charge, position, momentum]  contains methods getPosition(), getMomentum(), setPosition(position), setMomentum(momentum)

physics.Field contains methods getField([position]), setField(strength, direction, [position])

Later to be expanded with constructors for E, B and other fields. Since we are dealing with constant homogenious fields we can omit the Position argument, but it can later be used by the PIC.

physics.Force contains methods getForce(particle, field)

This should be a UTILITY CLASS and therefore contain a private constructor. May also be unnecessary because it would only be used by math.NI and cause unnecessary method calls. It can be written into each NI method but that leads to code duplication.

math.NI contains methods Euler(particle, field), RungeKutta(particle, field)...

UTILITY CLASS for Numerical Integration

math.NI.Euler(particle, field, step) uses (instance of)Particle.get/setPosition and getForce(particle, field), should also contain collisions with walls. Basically the physics.Particle2d.algorithm() method.

physics.Simulation()

Main class that starts the simulation, i.e. creates an Array of Particles at random positions and calls math.NI.Euler() for each particle. Should also contain all a methods to interact with ui.

The strict separation between the Simulation, the Euler and the UI classes will hopefully make it easier to implement Threads in the future as well as lead to a

