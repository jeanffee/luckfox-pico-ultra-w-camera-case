# Luckfox Pico Ultra W Camera Case

[中文](README.md)

A 3D-printed desktop camera case for the **Luckfox Pico Ultra W**. It holds the MIS5001 camera (B lens), the PoE module and an external folding WiFi antenna. The stand tilts, and its hinge knob and nut are printed too.

![Render of the case](preview.png)

> **⚠️ Not test-printed yet.** Sizes come from the maker's published data, measurements from photos, and software checks. All pictures are renders. Print the small parts first to check the fit, and please open an issue with your results.

## What is inside

![Exploded view](exploded.en.png)

From front to back: front shell, lens holder, camera, PoE module, board, back cover and antenna. The printed knob and nut lock the base. The board, camera, PoE module and antenna are simplified models, and the camera ribbon and antenna lead are not shown.

## Hardware

| Part | Notes |
|---|---|
| Board | Luckfox Pico Ultra W (WiFi, Ethernet, USB-A, USB-C) |
| Camera | MIS5001 5MP Camera **(B)**, 14 mm lens hood, ribbon about 18 cm. The (A) lens is longer and does not fit |
| Power | Luckfox PoE module, or USB-C |
| Antenna | Folding WiFi antenna with a snap-in base and a thin lead |

The body is about 60 × 76 × 49 mm and the base is 74 × 90 mm. The tilt is designed to run from 15° down to 30° up.

## Printing

[luckfox_camera_case.3mf](luckfox_camera_case.3mf) has every part, or download the STL files one by one. It takes about 96 g of PETG. Software checks found no need for supports in the supplied orientation. ABS and ASA are also options.

| Part | File | Layer | Walls | Infill |
|---|---|---|---|---|
| Front shell | [shell.stl](shell.stl) | 0.20 mm | 3 | 15% |
| Back cover | [back_cover.stl](back_cover.stl) | 0.20 mm | 3 | 25% |
| Lens holder | [lens_plate.stl](lens_plate.stl) | 0.20 mm | 3 | 25% |
| Tilting base | [base.stl](base.stl) | 0.20 mm | 4 | 40% |
| Hinge knob | [hinge_knob.stl](hinge_knob.stl) | 0.16 mm | 5 | 60% |
| Hinge nut | [hinge_nut.stl](hinge_nut.stl) | 0.16 mm | 5 | 60% |

Suggested order:

1. Print the knob and nut. The nut should run all the way down by hand.
2. Print the back cover and try the antenna. Its 10.6 mm hole was estimated from a photo, give or take about 0.4 mm.
3. If both fit, print the other three parts.

You also need **16 M2×6 self-tapping screws**, a PH0 screwdriver and tweezers.

## Assembly

Disconnect the power, take photos of how the ribbon and antenna lead are plugged in, then unplug them.

1. **Camera to lens holder:** pass the lens through the hole from behind and fit 4 screws.
2. **Lens holder to front shell:** the ribbon side faces the hinge lug. Fit 4 screws.
3. **Board to back cover:** sockets facing up, fit 4 screws. Do this before the PoE module goes on, because it covers the top two.
4. **Antenna:** feed the lead through from outside, then press the base until it clicks. If it is too tight, sand the hole slightly. Press the small round plug straight down onto the board.
5. **PoE module:** line up both sets of pins before pressing, and keep the antenna lead clear.
6. **Ribbon:** plug it into the narrower ribbon socket. The wider one is for a display.
7. **Close the case:** fold the spare ribbon in round bends at least 6 mm across. Push the cover flat and fit 4 screws.
8. **Base:** the longer end faces the back. Slide the lug between the two ears, press the nut into its hex pocket, and screw the knob in from the other side.

Notes:

- Stop turning each self-tapping screw as soon as it touches the board or plastic.
- Tighten the knob by hand only, and stop once the case no longer sags. Too much force may split the thin ear along its layers.
- Watch it for the first half hour of use and feel the case and plugs for overheating. Temperatures with PoE have not been measured.
- Have someone who knows hardware check the finished build before you use it.

![Port sides](preview_ports.png)

| Tilted down | Tilted up |
|---|---|
| ![Tilted down](preview_tilt_down.png) | ![Tilted up](preview_tilt_up.png) |

## Changing the design

- [step/](step/): STEP files of the six parts and the full assembly, for FreeCAD, Fusion, SolidWorks and others. The board, camera and antenna in the assembly are simplified models for checking positions only.
- [source/](source/): parametric plain-text sources, with comments on sizes and the reasons for them. The format is Partdown, used by Claude's 3D Builds. Without that tool, use the STEP files.

| Feature | Size |
|---|---|
| Board mounting holes | 45.10 × 45.10 mm, Ø2.7 |
| Camera mounting holes | 21.0 × 13.5 mm |
| Lens hole | Ø16 mm |
| Ethernet opening | 16.74 × 14.0 mm |
| USB-A opening | 16.7 × 8.7 mm |
| USB-C opening | 13.05 × 7.2 mm |
| BOOT / RESET pinholes | Ø2.4 mm, 5.80 mm apart |
| Antenna hole | Ø10.6 mm (estimate) |
| Self-tapping pilot holes | Ø1.7 mm |

## About

A personal project, not affiliated with Luckfox. Designed with help from Claude.

## License

[MIT](LICENSE). Use, change and sell it freely, as long as you keep the copyright notice.
