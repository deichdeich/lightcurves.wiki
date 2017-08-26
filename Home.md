# galc.py documentation

## overview
Every lightcurve is calculated in an instance of a `galc.Lightcurve()` object.  This object has a function, `time_evolve`, which iterates through each timestep in the observer's frame, and calculates the following quantities:

- The coordinates of the equal arrival time surface (EATS)
- The Lorentz factors, magnetic field, and frequencies across that surface
- The intensities and resulting luminosities of those frequencies.

In addition, there are several time-independent quantities which are calculated before the main time evolution.  These include:
- The radius and theta coordinates of the fireball in its own center-of-mass frame.
- The distributions of energy and Lorentz factor as functions of theta.
- The Lorentz factor of the shock, the fraction of mass swept up at a given radius, and the laboratory time of each (r, th) bin.

The code then outputs luminosity data in units of erg/s for a given frequency in one column, and time in seconds in the other.  Outside the Lightcurve object are functions to convert the data to flux/day, and to plot the data with `matplotlib`.