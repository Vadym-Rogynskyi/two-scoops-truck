# Two Scoops

An ice cream truck with twelve flavors and a melting problem. Build a cone, eat it before it drips, find out where we are parked.

**Live site:** https://vadym-rogynskyi.github.io/two-scoops-truck/

![Screenshot of Two Scoops](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Cone stacker that wobbles and topples if you get greedy
- Melt simulation tied to a thermometer
- Lick to eat, bite to finish
- Truck map that moves with the time of day
- Flavor board that sells out

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
