# SELENE — Lunar Descent

A low-poly 3D lunar lander game built with Three.js. Guide the lander to the illuminated landing pad without running out of fuel; a safe touchdown requires low vertical and horizontal speed and a level craft.

## Play

Open `index.html` in a modern browser with an internet connection (Three.js and the display font load from CDNs). If your browser restricts local modules, serve the folder locally:

```sh
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Controls

- **Left / Right arrows** (or **A / D**): rotate the lander
- **Space** (or **Up / W**): fire the engine
- **R**: restart after landing or impact
- **Touch screens**: use the on-screen rotate and thrust buttons

Land gently on the glowing pad. Keep your speed low and the lander upright; the flight instruments show altitude, velocity, fuel, and approach status.
