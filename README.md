# Deki LovyanGFX Integration

> **Deprecated: use [deki-display](https://github.com/dekiengine/deki-display).**
> This package gets no more releases after 0.50. deki-display is Deki's own
> display library: the common panels, buses and touch controllers (their
> start-up tables ported from LovyanGFX), with tear-free frames and only the
> rectangles that changed sent, and no external library to build. A panel it
> does not know yet is added to deki-display. The
> LilyGO boards already use it. The Package Manager no longer offers this
> package, and a project that has it lists it among the checks when it opens
> in 0.50.

## Moving to deki-display

1. Add `deki-display` to the project (Package Manager), and remove
   `deki-lovyangfx-integration`.
2. In the boot scene, replace each component:

   | This package | deki-display |
   |---|---|
   | `LGFXDisplayPanel` (SPI or parallel panel) | the bus's component, then `DisplayPanelComponent` |
   | `LGFXTouchPanel` | the touch bus's component, then `TouchPanelComponent`, after the display |

   Set the controller, pins, size, rotation and offsets again on the new
   components; deki-display's README lists each setting.
   Touch sends the same press, moves and release, in the same order
   (`PanelTouchInput`), so a scene behaves the same.
3. A LilyGO board from deki-lilygo-boards needs only **Update** on the
   project's copy of the board: its boards moved to deki-display in 0.20.

Docs: https://dekiengine.github.io/deki-lovyangfx-integration/ (components and properties, generated from the code)

LovyanGFX display and touch panel driver integration for the Deki Engine.

Part of [Deki Engine](https://github.com/dekiengine/deki-engine).

## Namespace

Types live in `DekiLovyanGfx`. Scene files store the qualified name, and so does code:

```cpp
using namespace DekiLovyanGfx;
obj->AddComponent<SomeComponent>();
```

## Install

Package Manager in the Deki Editor, or `DekiEditor --packages-add deki-lovyangfx-integration <project>`.

## Dependencies

| Dependency | Type |
|---|---|
| `deki-i2c` | Deki package |
| `LovyanGFX` (1.2.29) | External (FreeBSD License) |

## Panels and buses

`LGFXDisplayPanel` drives ILI9341, ST7789, ST7789P3, ST7735, GC9A01 and SSD1351
panels over SPI or an 8/16-bit parallel bus, and the RM67162 AMOLED over QSPI.
`ST7789TDeck` is the LilyGO T-Deck's ST7789 with the voltages its panel needs.
`LGFXTouchPanel` reads FT5x06, GT911, CST816S/T and XPT2046 controllers.

The RM67162 and the QSPI bus go together: set `busType` to `QSPI`, the clock on
`clkPin` and the four data lines on `io0Pin`..`io3Pin`. That panel ignores a
write whose start or size is odd along its short axis, so partial presents on
it are widened to even rows. Compile-checked, not yet run on hardware.

For ready-made boards see the `deki-lilygo-boards` package.

## Partial present (untested on hardware)

`LovyanGFXDisplay::PresentRegions` collapses the changed rectangles to row
bands and pushes each through two small DMA-capable staging bands (converted
to RGB565 and byte-swapped for big-endian panels there). The same staging path
now serves full presents of a direct or passthrough buffer with `swapBytes`
on, so the engine's framebuffer is no longer byte-swapped in place. Written
in September 2026 against the API the full path already used and compile-checked
only: run a project with the Rendering setting `redrawChanges` on and report
what you see.

## Community

Questions, ideas and what you made with Deki: [the Deki Discord](https://dekiengine.com/discord/).

## License

Apache 2.0. See [LICENSE](LICENSE).

Third-party licenses are listed in [NOTICE](NOTICE).
