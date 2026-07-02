# Floating Compression — a Tensegrity Working Model

An interactive workbench for **tensegrity structures** in the tradition of Buckminster
Fuller: rigid struts in compression, floating in a continuous net of cables that carry
only tension.

Import any 3D object as FBX, place attachment points on its surface, string cables
between them, and press **Simulate** — the structure finds its own form under gravity
and prestress.

[https://adpchrgruber.github.io/dp_adv_tensegrity_lab/](https://adpchrgruber.github.io/adp_adv_tensegrity_lab/)

## Use

1. **Add objects** — load an FBX file, or use the built-in strut / box. An **anchor**
   is a fixed point in space for hanging structures.
2. **Add points** — click anywhere on an object's surface to place an attachment point.
3. **Add cables** — click two points to connect them. Cables are tension-only: they
   pull when stretched, go slack when not. Slack cables render grey; under load they
   turn blue, darkening toward black as tension rises.
4. **Simulate** — gravity, cable stiffness, damping and **prestress** (rest length as a
   fraction of the drawn length — lower it to tighten the whole net) are tunable live.
   **Reset** returns to the editing pose.
5. **Pin** any object in the list to make it static during simulation.

The **3-Strut Prism** preset builds the classic simplex (three struts, nine cables,
150° twist) as a known-good reference.

Keys: **G** move · **R** rotate · **S** scale · **Del** remove · **Esc** deselect.

## Notes

- Single self-contained `index.html` — no build step, no server logic. Rendering and
  FBX parsing by [three.js](https://threejs.org), rigid-body dynamics by
  [cannon-es](https://github.com/pmndrs/cannon-es), both loaded from CDN.
- Cable forces are applied at the exact attachment points, so off-centre attachments
  produce realistic torques.
- Run locally by serving the folder (e.g. `python3 -m http.server`) or opening
  `index.html` directly.
