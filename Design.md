- [Simulation Area Boundaries](#boundaries)
- [Particle and Cell Iteration (Parallelization)](#parallel)

## <a name="boundaries"/>Simulation Area Boundaries 

When talking about the boundary of the simulation area we distinguish

- **Particle Boundaries (PB):** Determine how does the particle behave when it crosses the simulation area.
- **Grid Boundaries (GB):** Determine what value is retrieved when we ask for a cell outside of the simulation area.

Currently, two types of PB and GB are supported

- **Hardwall Boundaries** 
	- In PB case the particles are reflected from the edge of the simulation area
	- In GB case there is a special stripe of extra cells around the whole simulation area which can be used to interpolate to and from.

- **Periodic boundaries**
	- In PB case the particles reappear at the other end of the simulation area.
	- In GB case if we ask for a cell which is outside of the simulation area on the left side we get a cell from within the simulation area on the right side.

### Particle Boundaries Implementation

A simplified design of the particle boundaries is revealed in the class diagram below

[[/images/particle-boundaries.png|alt=Particle Boundaries|width=500|height=400]]

The real class diagram can be found [here](/images/true-particle-boundaries.png).

### Grid Boundaries Implementation

## <a name="parallel"/>Particle and Cell Iteration (Parallelization)