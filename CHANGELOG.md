# Changelog

Notable changes to `deki-lovyangfx-integration`. Engine and editor changes are in the
[engine changelog](https://github.com/dekiengine/deki-engine/blob/master/CHANGELOG.md).

A package's `minEngine` names the engine version it needs. Before 1.0 a
breaking change bumps the minor across the editor, the engine and every
package together, so a package with no changes of its own is still released
alongside one that has them.

## Unreleased

### Changed
- Code moved off C idioms, with no change in behaviour: `()` in place of
  `(void)` in parameter lists.

## 0.50.0

### Deprecated
- This package is deprecated in favour of deki-display, Deki's own display
  library, and gets no more releases after 0.50. `package.json` says so
  (`deprecated`, `replacedBy`): the Package Manager no longer offers it, and
  a project that has it is told what to use instead. The README says how to
  move.

## 0.40.0

### Changed
- `minEngine` 0.40.0: built against engine 0.40.0. A build of this package
  from before does not load and is rebuilt.

## 0.22.0

### Changed
- Translations are keyed by the editor's names with their acronyms ("I2C Port",
  "SPI Host" rather than "I 2c Port", "Spi Host"), which the 0.22 editor shows.
- `minEngine` 0.22.0: built against engine 0.22.0. A build of this package
  from before does not load and is rebuilt.

## 0.21.0

### Changed
- Async Present's tooltip says which core the sender runs on and at
  what priority, so a task of your own can be placed around it.

## 0.20.0

### Added
- `ST7789TDeck` panel type: the LilyGO T-Deck's ST7789 module, started with
  the voltages and gamma of LilyGO's own setup for it, and VCOM 0x19.
  LovyanGFX's ST7789 init leaves this panel with a fading ghost of what it
  showed before. It takes `rgbOrder` on.
- Big-endian RGB565 (`DEKI_RGB565_BIG_ENDIAN`): an RGB565 frame is swapped only when
  the panel takes the other byte order than the build (`swapBytes` differs
  from `Deki::kRGB565BigEndian`), so a big-endian build sends frames to an
  SPI panel without a swap. `asyncPresent` works in such a build.

### Fixed
- With a UI overlay showing, a frame the engine draws straight into (direct
  or passthrough) was byte-swapped in place for the panel, so the next frame
  blended against swapped pixels. It goes through the staging bands, which
  swap while copying, as it does without an overlay.
- A PSRAM display buffer was flushed from the cache before the byte swap
  wrote to it; it is flushed after.

## 0.19.0

### Changed
- `minEngine` 0.19.0: built against engine 0.19.0, whose component metadata records the package each class is in. A build of this package from before does not load and is rebuilt.

### Added
- Japanese, Simplified Chinese and Korean: `editor/lang/ja.json`, `zh.json`
  and `ko.json` translate the names, tooltips and enum values this
  package's components show in the Inspector.

## 0.18.2

### Added
- `asyncPresent` on the display panel: a frame is sent from the other core
  while the next is drawn, through two staging buffers in PSRAM. Drawing and
  sending each fit in a 60 Hz frame on a LilyGO T-Deck, one after the other
  they did not. On ESP32 with two cores; off by default.

### Changed
- A frame goes to the panel by DMA, in bands within one transaction: each
  band is converted while the one before is being sent. Each band used to be
  fed to the SPI FIFO by the CPU and waited for before the next was
  converted, the conversion and the transfer one after the other.

### Fixed
- An I2C touch panel no longer shares the display's bus. Shared, each touch
  read ended the display's SPI transaction, which broke a frame being sent
  from the other core.
- The backlight starts at full brightness (`blBrightness`, 255 by default),
  as it is after waking from sleep. It started at LovyanGFX's 127, a 1.2 kHz
  PWM wave, and a backlight driver that dims by counting pulses, as the
  LilyGO T-Deck's does, read every cycle of it as a step down and flickered.
- The touch panel's bounds group was labelled "Touch Panel
  DekiParticles::Bounds". The bounds' tooltips say they run along the panel
  before the display is rotated, and `offsetRotation`'s that it is added to
  the display rotation (it is not the display rotation).

## 0.18.0

### Changed
- `minEngine` 0.18.0. Reflection ABI 21: the package must be rebuilt.
- **Names follow the code style** (deki-engine/docs/codestyle): types, functions and enum values are PascalCase, constants kPascalCase, members m_PascalCase, locals and parameters camelCase. The code is formatted with clang-format 22.
- The functions the editor finds by name are PascalCase: DekiLovyanGFXRegisterComponents, DekiLovyanGFXGetAutoComponentCount, DekiLovyanGFXEnsureRegistered and the rest. Built against engine ABI 21; a build of this package from before does not load and is rebuilt.
- `DisplayRotation` values are PascalCase (`Portrait180`, `LandscapeMirror`, ...). Boot scenes that saved the old names still load.

### Removed
- The former names from before 0.16.0 (bare class names, and deki-gpio's
  `DekiEsp32::ESP32PinSetup`). A scene that old is upgraded with 0.17 first.

## 0.17.0

### Added
- **RM67162 AMOLED panels over QSPI** (LilyGO T-Display S3 AMOLED).
  `LGFXDisplayPanel` has a `QSPI` bus with four data pins (`io0Pin`..`io3Pin`;
  the clock, host and frequency are the SPI ones) and an `RM67162` panel type.
  The two go together, and the setup step says so when they are mixed up.
  The RM67162 ignores a write whose start or size is odd along its short
  axis, so partial presents on it are widened to even rows.
  Compile-checked, not yet run on hardware.

### Changed
- `minEngine` 0.17.0. Reflection ABI 20: the package must be rebuilt.
- **`usePsram` puts the framebuffer in PSRAM.** The engine now draws straight
  into the PSRAM buffer. Before, it refused it and kept a second,
  screen-sized framebuffer in internal RAM, so the setting saved nothing
  and a screen too big for internal RAM could not start at all.
- The display reports RGB565, its panels' format.
- `spiPort` takes 0 to 2, ESP-IDF's own host numbers (on an ESP32-S3,
  1 = SPI2 and 2 = SPI3). The tooltip named two hosts of the original ESP32.
- **LovyanGFX 1.2.29** (was 1.2.19): the first release that builds on
  ESP-IDF 6.x.

### Fixed
- A framebuffer of another size than the panel goes through the staging bands
  rather than the direct push, which read it with the panel's stride.

## 0.16.0

### Changed
- **Moved into the `DekiLovyanGfx` namespace.** Every component was declared at global
  scope, which made its identity a bare class name - the name a scene file
  stores and the name the registry keys on - so two packages defining one name
  collided there with nothing to tell them apart. Each component carries
  `DEKI_FORMER_NAME` with the name it was saved under before, so existing
  scenes load unchanged and are written back qualified on the next save.
  Code naming these types needs the namespace: `using namespace DekiLovyanGfx;` or a
  qualified name.
- Enum properties are stored by name rather than by number, so appending to an
  enum or reordering one no longer changes what a saved scene means. Files
  written before this still read.
- `minEngine` 0.16.0. Reflection ABI 17: the package must be rebuilt.

## 0.15.0

### Changed
- `Present` and `PresentRegions` take a `Deki::ColorFormat` instead of an `int`
  whose numbering lived in a comment and as literals in every display.
- Allocates through the engine, DMA buffers included, naming both the region
  and the DMA requirement rather than inferring either. The framebuffer's
  placement comes from the board's own config.

### Fixed
- A PSRAM cache flush sized an `RGB565A8` buffer at 2 bytes per pixel instead
  of 3. Sizes now come from `Deki::FrameBufferBytes`.
