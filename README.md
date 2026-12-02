# ZNode — 3D Industrial Factory Floor Model

An interactive 3D factory floor model built with **Three.js** (`@react-three/fiber` and `@react-three/drei`), depicting an enclosed industrial production hall with three modeled machine stations, overhead MEP infrastructure, dynamic status beacons, and real-time floor/energy views.

## 3D Scene Highlights

### Factory Hall Architecture (`frontend/src/components/FactoryRoom.jsx`)
- **Enclosed Industrial Bay (`380 × 640 × 248`)**:
  - Concrete shop floor with expansion joints, yellow safety aisle lanes, and a live **BRIGHT / DARK** floor surface toggle.
  - Dado-trimmed side and rear walls, clerestory side windows, structural steel I-columns, roof girders/purlins, ceiling skylights, and open south loading bays over an exterior apron.
- **Overhead MEP & Piping**:
  - Galvanized sheet-metal HVAC trunk and cross-branch ductwork with supply diffuser cones.
  - High-level overhead stainless steel pipe runs and gridded high-bay lighting fixtures.
  - Floor-level manifold piping and spherical pipe joints linking the three machine bays.

### 3D Machine Stations
| Station | Machine Type | Scene Position | Scale | Modeled Details |
|---------|--------------|----------------|-------|-----------------|
| **M1** | CNC Machine | `[-118, 0, 88]` | `2.5×` | Main housing with translucent viewing window, side electrical cabinet, operator console, base plate, yellow safety guard ring, `M1` nameplate, and overhead status beacon |
| **M2** | Furnace | `[0, 0, -168]` | `2.75×` | Stepped cylindrical plinth, glowing furnace chamber, top exhaust stack, base plate, yellow safety guard ring, `M2` nameplate, and overhead status beacon |
| **M3** | Rotary Kiln | `[132, 0, 96]` | `2.6×` | Horizontal cylindrical kiln drum on three support piers with intake/discharge end housings, base plate, yellow safety guard ring, `M3` nameplate, and overhead status beacon |

### Lighting, Camera & Interactivity (`frontend/src/components/Scene3D.jsx`)
- **Lighting & Tone Mapping**: ACES Filmic tone mapping (`exposure: 0.95`), hemisphere light, ambient fill, and shadow-casting directional lighting (`2048×2048` shadow map).
- **Camera Controls**: Bounded `OrbitControls` centered inside the hall (`target: [0, 0, -100]`, `minDistance: 40`, `maxDistance: 380`) with constrained polar and azimuth angles so rotation and zoom stay inside the factory interior.
- **Interactive Machine Selection & Status Beacons**: Clicking any 3D machine opens its details panel. Each machine's overhead emissive beacon globe and point light change color and glow intensity based on state (`#22c55e` green normal, `#f59e0b` amber warning/open, `#ef4444` red acknowledged, `#3b82f6` blue verifying).
- **Floor & Dashboard Views**: Toggle between the **3D** factory scene and **2D** floor plan (`Today`), alongside `Analytics` and `Savings` tabs.

## Viewing the 3D Model

### Open the 3D Scene (Frontend)

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Open `http://localhost:5173` in your browser to explore the 3D factory floor.

### Optional: Live State Animation (Backend + Simulator)

To drive live machine status beacons and dashboard readings in the 3D scene:

1. Start the local server from the repository root:
   ```bash
   npm install
   cp .env.example .env
   npm start
   ```
2. Start the telemetry generator in another terminal:
   ```bash
   cd simulator
   pip install -r requirements.txt
   python simulator.py
   ```
