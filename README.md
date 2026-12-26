# Planetary orbits in Excel

Where is a planet at a given moment? This workbook solves Kepler's equation in two ways and shows the orbit of each planet in 3D, with plain formulas and no macros.

![Orbit of Mercury over the ecliptic plane](images/orbit.webp)

- **Newton's method** finds the eccentric anomaly at 101 moments of the orbit.
- **A Bessel series** reaches the same value term by term.
- **A planet selector** (cell J16 of the Newton sheet) switches every table and chart.
- **A rotation matrix** places the orbit in space, with an adjustable point of view.

For Mercury, the most eccentric orbit, four Newton iterations bring the error down to about 1e-12, while ten terms of the Bessel series stay near 1e-8.

![Maximum error of both methods for Mercury](images/convergence.webp)

Open `planetary-orbits.xlsx` in Excel. More details at [jugabe.dev](https://jugabe.dev/projects/orbital-mechanics/).
