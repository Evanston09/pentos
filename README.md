# Pentos

Pentos is a five-axis 3D printing prototype built from an Ender 3 V2. The
retrofit adds a heated bed that tilts and rotates, so you can print different
sections at different angles or follow curved layers. A slicer runs in your
browser, and you can try it without a printer.

[Try the slicer](#try-the-slicer) · [Build the retrofit](#build-the-retrofit) · [Assembly manual (PDF)](hardware/pentos-assembly-manual.pdf)

## Try the slicer

Install **Python 3.13+** and [uv](https://docs.astral.sh/uv/). Run these commands
in a terminal.

```bash
git clone https://github.com/Evanston09/pentos-slicer.git
cd pentos-slicer
uv sync --locked
uv run python main.py
```

Open the address printed in your terminal, usually <http://localhost:8080>.
You can open projects right away. To generate a toolpath, install PrusaSlicer
and make sure the `prusa-slicer` command is on your PATH.

1. Click **Upload Model/Scene** and open `samples/support_tube_90deg_edge.pentos`
   from the slicer checkout. The elbow sample already has a cutting plane at
   the bend. If the model is out of frame, scroll down in the 3D view to zoom out.
2. Click **Slice**. In the preview, check the two toolpaths and the bed angle
   graph. Turn on **Simulation** and drag the slider to see the printer move
   through the job.
3. Click **Download G-code** to save the toolpath. To try your own model, go
   **Back to Setup** and upload an STL, 3MF, OBJ, or PLY file.

![Pentos setup showing an elbow with an angled cutting plane and the Slice button](docs/images/pentos-slicer-setup.jpg)

*Setup. The cutting plane divides the elbow into two sections.*

![Pentos preview showing two colored toolpaths and a graph of the bed angle](docs/images/pentos-slicer-preview.jpg)

*Preview. The change in bed angle marks the transition to the second section.*

### Choose a printing mode

- **Multiplanar** prints one section at a time. The bed stays fixed while each
  section prints and repositions for the next one. Use **Add Plane** or
  **Auto Planes** to divide your model.
- **Nonplanar** prints curved layers shaped by guide surfaces. Try
  `samples/flat_base_curved_top.pentos`.

The slicer guide covers Docker, print settings, and machine profiles.
[Read the slicer guide](https://github.com/Evanston09/pentos-slicer#readme)

## Build the retrofit

<img src="hardware/manual/assets/pentos-paper-render.png" alt="Pentos tilting and rotating build platform mounted on an Ender 3 V2" width="600">

The documented build uses an **Ender 3 V2**, a **90 × 90 mm heated bed**, and
two additional motors. The paper estimated about **$333** for the priced items
excluding the base printer, shipping, and tax.

1. Check the parts list and fit before ordering. [Bill of materials (CSV)](hardware/bom.csv) · [Full CAD assembly (STEP)](hardware/Pentos.step)
2. Print the four plastic parts. The hardware guide includes print orientation
   and pause projects for embedding the two homing magnets. [Hardware guide](hardware/README.md)
3. Assemble and mount the bed. [Illustrated assembly manual (PDF)](hardware/pentos-assembly-manual.pdf)
4. Set up Klipper and calibrate the bed center, rotation pivot, and travel
   limits for your build. Check clearances and bed wiring through the full
   range of motion. [Example Klipper config](klipper_configs/printer.cfg)

Before running generated G-code on the prototype, confirm that the slicer
profile matches your machine and review the planned moves for clearance.
The preview shows the planned motion. Full collision and reachability checks
are still outside the slicer's scope.

## Prototype results

The prototype printed three PLA samples per method for each shape. Job times
are averages and include heating, homing, and printing.

### 90° elbow

| Measure | Planar with supports | Multiplanar |
| --- | ---: | ---: |
| Total job time | 49.78 min | 40.10 min |
| Elbow mass | 2.54 g | 2.62 g |
| Support material | 1.15 g | 0 g |
| Total printed mass | 3.69 g | 2.62 g |

Reorienting the bed at the bend let Pentos print the elbow without supports.
That cut job time by **19.5%** and total printed mass by **29.0%**. Both tube
diameters were closer to their design targets. The inner diameter was 0.16 mm
undersized, compared with 0.53 mm for the supported planar print. The
multiplanar elbow had more even extrusion lines on the underside and a small
gap where the two sections met.

### Curved-top blocks

| Shape | Planar job time | Nonplanar job time | Change in part mass |
| --- | ---: | ---: | ---: |
| Concave top | 32.00 min | 31.62 min | +1.1% |
| Convex top | 31.31 min | 32.08 min | +2.5% |

Microscope photos showed fewer visible layer steps on both nonplanar blocks,
along with a few spots of apparent underextrusion. The largest average
dimensional error was in the nonplanar concave block's width, 0.38 mm over
its target. The surface comparison was visual. Mechanical strength remains
untested.
