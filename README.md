# Nazareth School — Main Block (Class of 2023)

> *"It is a 3D model of Nazareth Matriculation Higher Secondary School (Main Block). All the classroom placement is the same as it was for the 2023 passed-out batch..."*

Some places stay with you long after the final bell rings.

This project is a self-contained interactive 3D memory of the **Main Block** of **Nazareth Matriculation Higher Secondary School**, preserved with every wing, corridor, staircase, and classroom arranged just the way it stood for the **2023 passed-out batch**. Years pass, rooms get reshuffled, and batches move on — this little model freezes the campus in time so we can always walk back through those hallways whenever we miss it.

---

## Walking Back Through the Campus

Whether you spent your mornings rushing up the right-wing stairs, leaning over the courtyard railing between periods, waiting outside the labs, or heading up to the terrace for events, it's all here — **B + G + 3 + Roof**, covering **62 classrooms** (and **85 mapped spaces** in total) across the three wings *(the New Block is omitted)*:

- **Basement (`B`)** — Follow the central stairs down from the courtyard to the **Sports Room**.
- **Ground Floor (`G`)** — Step onto the sandy ground and revisit the **Principal Room**, **Founder Room**, **Office**, **Chemistry Lab**, **Computer Lab**, **Staff Room**, and the ground-floor classrooms (`6H`, `8E`–`8H`, `9E`, `9F`, `9J`, `11D`, `11G1`, `11G2`).
- **First Floor (`1`)** — Walk past the **Library**, **Biology Lab**, **Physics Lab**, **Staff Room**, and classes (`6F`, `6G`, `9G`, `11H`, `11K`, `11L`, `12E1`, `12E2`, `12F`, `12G1`, `12G2`, `12H`, `12K`, `12L`).
- **Second Floor (`2`)** — From the **Coordinator** room and **Staff Room** to the back-to-back rooms in the left wing and the classrooms across all three wings (`II`–`V`, `6A`–`6E`, `7G`, `9H`, `10E`–`10H`, `10J`, `11C`, `11E`, `11F`, `11J`, `12J`).
- **Third Floor (`3`)** — Up at the top floor with the **Chapel**, **Staff Room**, and classes (`7A`–`7F`, `10A`–`10D`, `11A`, `11B`, `12A`–`12D`).
- **Roof Terrace (`Roof`)** — Look over the terrace with **Auditorium 1** above the left wing, **Auditorium 2** over the right half of the centre block, and the **Stair room** connecting down to the third floor.

> **Note:** Room sizes, wall height, the gate, basement arrangement, and interior equipment are illustrative — built to capture the layout and feel of the Main Block as we remember it.

---

## Explore the 3D Model

The entire viewer lives in a single standalone file ([`index.html`](index.html)) with no build step or external dependencies required — everything (Three.js, fonts, and the compressed 3D model) is bundled inside.

### How to Run
1. Clone or download this repository (or open [`index.html`](index.html) directly).
2. Open `index.html` in any modern browser with **WebGL 2** enabled.

### Controls & Features
- **Orbit, Zoom & Pan:** Drag to orbit, scroll (or `+` / `-`) to zoom, right-drag (or two-finger drag on mobile) to pan.
- **Floor Cutaways (`All`, `B`, `G`, `1`, `2`, `3`, `Roof`):** Slice the building floor by floor, drop down to the basement Sports Room, or step out onto the roof terrace.
- **Wing Focus:** Jump straight to **Overview**, **Left wing**, **Centre**, or **Right wing**.
- **Room Directory & Search:** Find any class or room in seconds (press `/` or `f` to search, `Enter` to jump to the room, and `←` / `→` to cycle through doors on the same floor).
- **See Inside & Opposite Door:** Click any room to fly to its door, hit **See inside** to peek into the room, or use **Opposite door** to flip between back-to-back classrooms.
- **Staircases:** Click the central stairs to drop to the basement, or search/select **Stairs** in the right wing to inspect each floor landing.
- **Floor Plan, Labels & Export:** Toggle room labels, switch to a top-down floor plan view, or download the raw 3D model directly via the **GLB** button (`Main-School.glb`).

---

## License

This project is shared under a custom batch-specific license — see [`LICENSE`](LICENSE) for full details:

- **2023 Passed-Out Batch (Nazareth Matriculation Higher Secondary School):** Full permissions to use, view, modify, download, remix, and share.
- **Everyone Else:** View-only access to explore the 3D model for personal viewing.

Bundled third-party components in `index.html` remain under their respective licenses: [Three.js](https://threejs.org/) (MIT), [fflate](https://github.com/101arrowz/fflate) (MIT), and [DM Sans](https://github.com/googlefonts/dm-fonts) (SIL Open Font License 1.1).

---

*For the Batch of 2023 — once a Nazarene, always a Nazarene.*
