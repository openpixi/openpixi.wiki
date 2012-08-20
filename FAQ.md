### How do I avoid the ArrayIndexOutOfBoundsException in the interpolation code when my particles get too fast?

You can use the relativistic solvers which limit the maximum particle speed. If for example you want to make sure that the particle does not move further than the width of a cell you can use the following set up code

	Settings settings = new Settings();
	settings.setParticleSolver(new BorisRelativistic(
			settings.getSimulationWidth() / settings.getTimeStep()));