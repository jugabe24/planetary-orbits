# Planetary orbits in Excel

Where is a planet at a given moment? This workbook answers it for the eight planets by solving Kepler's equation in two different ways, and shows each orbit in 3D. Everything is done with plain formulas, without macros.

![Orbit of Mercury over the ecliptic plane](images/orbit.webp)

## The problem

A planet moves faster when it is close to the Sun, so its position is not proportional to time. Kepler's equation relates the time, through the mean anomaly $M$, to the position, through the eccentric anomaly $u$:

$$M = u - \varepsilon \sin u$$

where $\varepsilon$ is the eccentricity of the orbit. There is no elementary formula for $u$, so it has to be computed numerically.

## Two ways to solve it

| Method | Idea | Mercury, maximum error |
|---|---|---|
| Newton's method | Improves an initial guess step by step | About 1e-12 after 4 iterations |
| Bessel series | Adds the terms $\frac{2}{n} J_n(n\varepsilon) \sin(nM)$ | Close to 1e-8 with 10 terms |

Mercury is the hardest case, because it has the most eccentric orbit.

![Maximum error of both methods for Mercury](images/convergence.webp)

## How to use it

Open `planetary-orbits.xlsx` in Excel.

- **Choose a planet** from 1 (Mercury) to 8 (Neptune) in cell J16 of the *Newton* sheet. Every table and chart in both sheets changes with it.
- **Turn the 3D view** with the azimuth and the elevation. The orbit is placed in space with a rotation matrix.
- **Exaggerate the Z axis** to make the inclination of the orbit visible.

More details at [jugabe.dev](https://jugabe.dev/projects/orbital-mechanics/).
