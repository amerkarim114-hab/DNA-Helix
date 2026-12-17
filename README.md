<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# Helix

A DNA double helix built from its real numbers, not from a model file.

## What it does

- **Real B-DNA geometry** - 10.5 base pairs per turn, 3.4 Å rise per pair, 10 Å radius, which puts one full turn at 35.7 Å
- **Both strands** - a backbone of points on the helix with tube segments between them, the second strand turned half a turn around the axis so every rung crosses the middle
- **Base pairs** - adenine, thymine, guanine and cytosine each in their own colour, with two hydrogen bonds drawn for A-T and three for G-C
- **A replication fork** - the fork slider unwinds the strands from one end, the way a helicase opens the duplex
- **A-, B- and Z-DNA presets** - the three real forms, with their own twist, rise and radius
- **Sequence readout** - the base sequence printed under the controls, with GC content on a slider

## Controls

- Drag to orbit, scroll to zoom
- Base pairs, twist, rise, radius, fork and GC content all rebuild the molecule live

## Built with

JavaScript, Three.js and WebGL. The helix maths, the base pairing and the readouts are written for this project and checked against the published dimensions.

## Author

Amer Karim

## Run it

Open index.html in a browser, or visit the GitHub Pages link.
