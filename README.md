# Circuit Lab

A browser circuit workbench for arranging modular components, wiring simple circuits, and running DC simulation.

## What is inside

- React source in `src/`.
- Component registry in `src/modules/registry.js`.
- Modified nodal analysis logic in `src/sim/mna.js`.
- Simulation runner in `src/sim/runSimulation.js`.
- esbuild bundle outputs in `bundle.js` and `bundle.css`.

## Development

```bash
npm install
npm run build
python3 -m http.server 8000
```

For watch mode:

```bash
npm run dev
```

## Status

Interactive electronics-learning prototype.
