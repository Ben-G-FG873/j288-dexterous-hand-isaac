# J288 dexterous hand for Isaac Sim

This standalone hand has 16 actuated joints and four rigid printed fingertips.
Each fingertip uses the project's single-piece CAD design. Each motor uses the project's simplified housing.
The base model runs with Isaac Sim and supports physical contact on all four fingertips.

[Download the full hand package, including URDF and meshes](https://github.com/Ben-G-FG873/j288-dexterous-hand-isaac/raw/refs/heads/main/downloads/J288-public-hand-v0.1.0.zip) · [SHA-256 checksum](downloads/J288-public-hand-v0.1.0.zip.sha256)

## Open the hand

1. Extract the full model archive into one folder. Keep the folder structure.
2. In Isaac Sim 6.2, open `Fixed_Wrist_Bench.usda` and select **Play**.
3. To watch a bend and return, run `python move_hand.py` with the Python executable from your Isaac Sim installation. Add `--headless` to run the angle check without opening a window.

For an arm, reference `Hand/payloads/Hand_base.usd` and connect the arm flange at
`/Hand/Links/palm/WristMount`. The standalone asset `Hand/Hand.usda` includes a fixed wrist.

## Model files

| File | Use |
| --- | --- |
| `cad/Fingertip_Printed.step` | Editable solid exported from the project fingertip |
| `cad/Fingertip_Printed_mm.stl` | Printable fingertip mesh in millimetres |
| `robot_description/J288.urdf` | Robot description with relative paths to the supplied meshes |
| `check_printed_tips.py` | Move a spherical probe towards and away from each fingertip |

The USD convention is metres, kilograms, and Z up. The index base is at +5° at home.
The ring base is at −5°. The other joints are at 0°. Native USD drive targets measure
displacement from home. URDF joint angles use the physical angles.

The printed tip uses a rigid convex contact surface. The estimated mass of one tip
is 7.44 g at an assumed density of 1.20 g/cm³. The distal link inertias include this mass.
The simulation retains the mass of small mounting hardware whose CAD geometry is omitted.

## Optional DM-Tac FM

The default hand uses ordinary PhysX contacts. To use an optional sensor, supply a
compatible USD layer and its runtime separately. Each distal link has a
`FingertipMount` frame. The four distal links are `finger1_l4`, `finger2_l4`,
`finger3_l4`, and `thumb_l4` under `/Hand/Links`. A replacement layer can
deactivate `FingertipMount/PrintedTip` on each link, attach its own geometry,
and set the link mass and inertia for its hardware.

To load your own layer, save a private bench file with the following contents.
Set both relative paths for the location of that file.

```usda
#usda 1.0
(
    defaultPrim = "Hand"
    metersPerUnit = 1
    upAxis = "Z"
    subLayers = [
        @./my_fingertips.usda@,
        @./Fixed_Wrist_Bench.usda@
    ]
)
```

Open your bench in Isaac Sim or pass its path to `python move_hand.py --bench`.
The DM-Tac integration, sensor files, and runtime stay in the user's private installation.

## Verification

Isaac Sim 6.2 passed all 48 mandatory Robot Assets checks. A physical probe made and
released contact on each of the four printed tips. The URDF and USD link transforms
matched at home and at 16 single-joint test poses. The local optional sensor integration
also detected contact on all four digits with the hand open and bent.

## License

The project-owned model assets use CC BY 4.0. The Python scripts use MIT.
Credit the J288 dexterous hand contributors when you reuse the assets.
[License terms](LICENSE.md)
