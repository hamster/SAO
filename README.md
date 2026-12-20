# SAO — Shitty Add-Ons (a.k.a. Simple Add-Ons)

**The definitive guide to understanding, designing, and building SAOs for conference badges.**

<!-- TODO: hero photo of a badge covered in SAOs -->

## What is an SAO?

A **Shitty Add-On** or **Simple Add-On** is a small, usually artistic circuit board that plugs into a standard connector on an electronic conference badge, like the ones at DEF CON, Hackaday Supercon and many other cons. The badge provides power, and often an I²C bus plus a couple of GPIO pins. The add-on provides blinkenlights, art, sensors, games, or whatever else you can fit on a tiny PCB.

They're simple on purpose. The bar to entry is low, the community is welcoming, and a first SAO can be little more than an LED and a resistor. SAOs are traded, collected, and stacked on badges, and for many people they're the gateway into PCB design.

Both names are correct. "Simple Add-On" works better in classrooms, workplaces, and anywhere else "shitty" won't go over well.

## Feedback and quick help

The badge making community is here to help. Join us on the BadgeMakers Discord: https://discord (dot) gg (slash) R4jGhTqJ3J (obfuscated to cut down on spam)

## Pick your path

**Table 1: Where to go in this guide**

| I want to…                                               | Go here                                       |
| -------------------------------------------------------- | ------------------------------------------------ |
| Learn where SAOs came from                               | [A History of the SAO](docs/history.md)          |
| Understand the different versions of the standard        | [SAO Versions](docs/versions.md)                 |
| See exactly how the connector is oriented                | [The Connector](docs/connector.md)               |
| Make my first SAO (you can do it!)                       | [So You Want to Make an SAO](docs/getting-started.md) |
| Find a quick answer, gotcha, or pro tip                  | [Tips & Tricks](docs/tips-and-tricks.md)         |
| Grab footprints, 3D models, links, and videos            | [Resources](docs/resources.md)                   |
| Start from a working KiCad project                       | [Example Project](hardware/example-project/)     |
| Discuss or propose changes to the standard               | [Future Revisions](docs/future-revisions.md)     |

## Quick reference

> [!IMPORTANT]
> This covers the current **v1.69bis** standard, also known as **v2**. For the original 4-pin v1 layout and other variants, see [SAO Versions](docs/versions.md).

### Pinout (v1.69bis, 2×3)

<!-- Mirror of the canonical table in docs/versions.md. Edit that one first, then copy it here. -->

**Table 2: v1.69bis pinout**

| Pin | Signal | Notes                                  |
| :-: | ------ | -------------------------------------- |
|  1  | VCC    | 3.3 V supplied by the badge            |
|  2  | GND    | Ground                                 |
|  3  | SDA    | I²C data                               |
|  4  | SCL    | I²C clock                              |
|  5  | GPIO1  | General purpose, badge-defined         |
|  6  | GPIO2  | General purpose, badge-defined         |

### Orientation

<!-- TODO: orientation diagram (badge side + SAO side), with key notch and pin 1 clearly marked -->
<!-- TODO: link to 3D render and photo -->

*Diagram coming soon. Full details, photos, and 3D models are on [The Connector](docs/connector.md) page.*

### Key numbers

**Table 3: Key numbers**

| Item                 | Value                                 |
| -------------------- | ------------------------------------- |
| Pin pitch            | 2.54 mm (0.1")                        |
| Badge side           | *TODO: connector type / part number*  |
| SAO side             | *TODO: connector type / part number*  |
| Supply voltage       | 3.3 V                                 |
| Current budget       | *TODO*                                |
| I²C pull-ups         | *TODO: who provides them*             |

## Repository layout

```
.
├── README.md               ← you are here
├── docs/                   ← topic pages
│   └── images/             ← diagrams, photos, renders used in the docs
└── hardware/
    ├── kicad/
    │   ├── footprints/     ← SAO connector footprints (badge + add-on side)
    │   └── symbols/        ← schematic symbols
    ├── 3d-models/          ← STEP / WRL models of connectors and SAO outlines
    └── example-project/    ← complete, working KiCad SAO to copy as a starting point
```

## Contributing

Corrections, photos, tips, and links are all welcome. Open an issue or pull request. Ideas for changing the standard itself belong in [Future Revisions](docs/future-revisions.md).

## License

[CC0 1.0 Universal](LICENSE). Public domain, so use it for anything.

**Exception:** third-party images in [docs/images](docs/images/) are not covered by CC0. They remain the property of their respective owners. See the [image credits](docs/images/README.md#credits) for sources and terms.
