# Spur Gear Pair Calculator

A browser-based engineering tool that sizes and checks a 20° full-depth spur gear pair. It draws both gears from true involute geometry, animates them meshing at the real ratio, and runs a strength check with safety factors — all live as you change the inputs.

**Live demo:** https://turkayzenginn-wq.github.io/gear-calculator/

![Screenshot](screenshot.png)

## Features
- **Geometry:** pitch, tip, root and base diameters, centre distance, circular pitch, contact ratio
- **Kinematics & forces:** gear speed, torques, pitch-line velocity, tangential/radial/total tooth force
- **Strength check:** Lewis bending stress with Barth velocity factor, Hertz contact stress, safety factors for pinion and gear
- **Design checks:** undercut/interference limit for the given ratio, face-width range (3p–5p), contact ratio, high-speed warning
- **Material presets** (through-hardened 200/300 HB, carburized 58 HRC) or custom allowable stresses
- Animated, to-scale involute gear drawing; one-click "Copy results"; inputs remembered between visits
- Works on desktop and mobile, light and dark mode; single HTML file, no dependencies

## Method
Based on Shigley's *Mechanical Engineering Design*: Lewis form factors for 20° full-depth teeth, Barth/AGMA velocity factors by manufacturing quality, elastic coefficient for steel on steel (191 √MPa).
This is a simplified preliminary check — use AGMA 2001 or ISO 6336 for a final rating.

## Run locally
Just open `index.html` in a browser.
