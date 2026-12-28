# Simulation Hub 🌍

A curated collection of interactive visual simulations exploring nature, space, and procedural generation. Built with modern Web Technologies and Three.js.

[**🚀 Launch Live Demo**](https://bferg314.github.io/simulations/)

## 🎨 Simulations

### 🌸 Floral Growth
Watch procedural flowers grow, bloom, and return to the earth in a mesmerizing cycle of life.
- **Tech**: Three.js, InstancedMesh, Custom Geometry
- **Features**: Wind simulation, growth cycles, dynamic coloring

### 🌌 Galactic Voyage
Embark on an infinite journey through procedurally generated star fields and galaxy formations.
- **Tech**: Three.js Points Material, Particle Systems
- **Features**: Infinite scrolling, depth of field, color grading

### 🌳 Whispering Trees
Observe ancient trees swaying in the wind as the day turns to night and the cycle continues.
- **Tech**: Three.js, Fog, Lighting
- **Features**: Day/Night cycle, atmospheric lighting, wind animation

### 🪼 Neon Jellyfish
Deep sea bioluminescent procedural lifeforms with physics-based tentacles.
- **Tech**: Three.js, Physics
- **Features**: Soft body simulation, bioluminescence

### 🐠 Digital Aquarium
An ecosystem of 150 autonomous fish driven by the Boids flocking algorithm.
- **Tech**: Three.js, InstancedMesh
- **Features**: Flocking behavior, predator avoidance

### 🐜 Ant Colony
A founding queen sinks a shaft, excavates a royal chamber, and raises a colony behind glass.
- **Castes**: Foragers, nurses and diggers, reassigned as the colony's needs change
- **Emergent nest**: Diggers cut galleries and haul spoil to a mound that grows at its angle of repose
- **Pheromones**: Trails recruit nestmates to food; ants navigate home by dead reckoning
- **Food economy**: A shared store feeds the brood and sets the queen's laying rate — starve it and the colony collapses
- **Weather & threats**: Rain floods tunnels and collapses them, and an antlion waits on the surface
- **Tech**: Canvas ImageData over a Three.js plane, cellular automata

### 🎐 Phase Chimes
A pendulum wave that plays itself. Pendulum *n* makes exactly *k + n* swings per cycle, so the row ripples, splits into two and three rows, looks random, and lines up again at the end of the cycle. Each bob strikes a chime.
- **Sound**: Struck-bar chimes scheduled ahead on the Web Audio clock, in five scales (pentatonic, just major, slendro, Dorian)
- **Physics**: Exact closed-form motion, or a "real pendulum" mode (RK4, full sin θ, air drag) that shows why real rows never quite realign
- **Views**: Three-quarter, top-down and end-on cameras; keys `R` release, `M` mute, `1`–`3` cameras
- **Tech**: Three.js with bloom, Web Audio, `node --test` for the maths ([details](simulations/phase_chimes/README.md))

### ❄️ Snowflake
A single snow crystal grows on a hexagonal grid under Clifford Reiter's local cellular model (2005).
- **Three conditions**: background vapour (β), vapour supply (γ) and diffusion (α). They are the model's own numbers, not temperature and humidity.
- **Presets from the paper's figures**: plate, sectored plate, broad star, stellar dendrite, fern, and a plate that sprouts dendrite arms
- **Conditions drift**: β and γ wander as the crystal grows, giving mixed forms like a crystal falling through a cloud
- **Nakaya inset**: where each form grows in real snow, redrawn after Libbrecht, as context only
- **Save PNG** of the finished crystal
- **Tech**: CPU cellular automaton on typed arrays, Canvas ImageData with fake relief, `node --test` checks for six-fold symmetry. Details and sources are in [simulations/snowflake/README.md](simulations/snowflake/README.md).

## 🔬 Biological Simulations (New!)
Interactive 2D simulations exploring the microscopic world.
 
### 💧 Pond Drop Microcosm
A simulated drop of pond water teeming with life.
- **Micro-Ecosystem**: Observe a food web of Algae, Bacteria, and hunting Paramecia.
- **Fluid Dynamics**: Entities drift with global micro-currents.
- **Visuals**: "Caustic" lighting shader, magnification zoom, and particle feedback on feeding events.
 
### 🌱 Soil Rhizosphere
An interactive view of the hidden "Wood Wide Web" beneath the soil.
- **Underground Ecosystem**: Watch root taproots dig deep while fungal mycelium networks branch out to find nutrients.
- **Layers**: Scientifically stratified soil horizons (Topsoil, Subsoil, Bedrock).
- **Symbiosis**: Visualized nutrient pulses traveling between fungal nodes and plant roots.
- **Interaction**: Water the soil or add organic matter to stimulate growth.
 
### 🩸 Blood Vessel Ecology
A high-fidelity hemodynamic simulation inside a blood vessel.
- **Hemostasis**: Use a scalpel tool to damage the vessel wall and watch platelets flock to form clots.
- **Dynamic Blood Pressure**: Adjust Cardiac Output to change flow velocity and pressure. High pressure (>190mmHg) causes spontaneous vessel rupture.
- **Immune Response**: White Blood Cells (Neutrophils) actively chemotax towards wounds to fight infection. It features clot aging and healing mechanics.
- **Tech**: PIXI.js, Custom Shaders for plasma.

### 🟡 Slime Mould
*Physarum polycephalum* foraging, after Jeff Jones's 2010 agent model.
- **Agents**: Tens of thousands of agents sense a chemical trail ahead, turn toward it, move and deposit, one agent per cell. The trail diffuses and decays.
- **Networks**: The mould links oat flakes with veins that keep remodelling. Light repels it.
- **Layouts**: A petri dish, bare agar, and a rough Tokyo map with 36 cities after Tero et al. (2010). The layout is approximate.
- **Interaction**: Click places an oat flake, shift-click places a light, right-click or long-press removes. There is a tool menu for touch.
- **Tech**: Typed arrays on the CPU, Canvas ImageData, Tweakpane. Parameter sources are in [its README](simulations/slime_mould/README.md).

## 🛠️ Technology Stack
- **Core**: HTML5, Vanilla JavaScript (ES6+)
- **Styling**: CSS3 (Variables, Grid, Flexbox, Animations)
- **3D Graphics**: [Three.js](https://threejs.org/)
- **2D Graphics**: [PixiJS](https://pixijs.com/) and [p5.js](https://p5js.org/), in some simulations
- **UI Controls**: [Tweakpane](https://tweakpane.github.io/docs/)

## 💻 Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/bferg314/simulations.git
   cd simulations
   ```

2. **Serve the application**
   Because this project uses ES Modules and separate simulation folders, you need a local web server to run it properly (opening `index.html` directly won't work due to CORS policies).

   **Using VS Code:**
   - Install "Live Server" extension.
   - Right-click `index.html` -> "Open with Live Server".

   **Using Node/NPM:**
   ```bash
   npx serve .
   ```

   **Using Python:**
   ```bash
   # Python 3
   python -m http.server 8000
   ```

3. **Open in Browser**
   Navigate to `http://localhost:8000` (or whatever port your server uses).

## 🧩 Shared Modules
`shared/` holds the small pieces every simulation uses:
- `clock.js`: a fixed-timestep clock. Simulation logic advances in 1/60 s steps however fast the display refreshes, pauses when the tab is hidden, and won't replay a long stall as a burst.
- `input.js`: tells a click from a camera drag, so orbiting doesn't plant or push things.
- `playback.js`: the pause and speed buttons (and Space to pause) for sims without a toolbar of their own.

## 📄 License
This project is open source and available under the [MIT License](LICENSE).
