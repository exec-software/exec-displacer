# Displacer

Displacer is Execute Software’s design system for web and native applications.
Use the same color roles, type scales, and spacing across a browser interface
and a desktop tool. The web library provides Lit components, the C library
draws widgets into a software canvas, and the Rust crate wraps native drawing,
themes, and fonts.

![Execute theme in Displacer’s web showcase, with buttons, input states, cards, and six color roles](docs/screenshots/execute-theme.png)

[Design reference](spec/README.md) · [Component coverage](PORTING.md) ·
[Development guide](docs/development.md) ·
[Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)

## Try the web showcase

With Node.js 22 and npm installed, run these commands from the repository root.

```sh
npm --prefix lib/libdisplacer-ts ci
npm --prefix lib/libdisplacer-ts run build
npm --prefix showcase/libdisplacer-ts ci
npm --prefix showcase/libdisplacer-ts run dev
```

Vite opens the showcase locally. The examples run without a backend or credentials.

| Page | What to try |
| --- | --- |
| [`index.html`](showcase/libdisplacer-ts/index.html) | Change the theme or language of a chat workspace. |
| [`execute.html`](showcase/libdisplacer-ts/execute.html) | Compare the Execute and Displacer Dark themes on the same controls. |
| [`editors.html`](showcase/libdisplacer-ts/editors.html) | Edit Matrix or Ny source and build a visual query with filter, sort, and limit nodes. |

The [editor controls](spec/components/editors.md) are a separate import,
`libdisplacer-ts/editors`. The host application supplies compiler analysis and
decides how to run queries. To test the editor models or build a static showcase, run

```sh
npm --prefix lib/libdisplacer-ts run test:editors
npm --prefix showcase/libdisplacer-ts run build
```

### Add a component to a web app

After building the library, run `npm install ../exec-displacer/lib/libdisplacer-ts`
from a sibling web project. Importing the package registers its custom elements.
Apply the theme explicitly in a browser entry point.

```ts
import { applyTheme, execute } from 'libdisplacer-ts'

applyTheme({ ...execute, fonts: { body: 'system-ui, sans-serif' } })
const button = document.createElement('ds-button')
button.textContent = 'Save changes'
document.body.append(button)
```

This example uses system fonts. The full [Execute theme](spec/themes/execute.md)
loads Space Grotesk and IBM Plex Mono from Google Fonts. See the
[theme guide](docs/development.md#execute-theme) for font and palette options.

## Build the native toolkit

The [C library](lib/libdisplacer-native) provides a retained widget tree,
layout, bitmap and TrueType text, and CPU rendering. Applications own the
window, input events, and display of the finished pixels.

Use CMake 3.20 or newer and a C17 compiler to build and run the renderer tests.

```sh
cmake -S lib/libdisplacer-native -B lib/libdisplacer-native/build -DDISPLACER_TESTS=ON
cmake --build lib/libdisplacer-native/build
ctest --test-dir lib/libdisplacer-native/build --output-on-failure
```

The optional [desktop showcase](showcase/libdisplacer-native) also requires
SDL2 development headers and a C++20 compiler. Build it after the C library.

```sh
cmake -S showcase/libdisplacer-native -B showcase/libdisplacer-native/build
cmake --build showcase/libdisplacer-native/build
./showcase/libdisplacer-native/build/displacer-sandbox
```

The demo uses a bitmap font by default. To try another typeface, pass a trusted
TrueType file as the first argument or set `DISPLACER_FONT`. Only load fonts
from trusted sources in both the C and Rust APIs.

## Draw from Rust

The [Rust crate](lib/libdisplacer-rs) builds the C sources in this checkout.
Use Rust 1.85 or newer and a C17 compiler. To run its tests, use
`cargo test --manifest-path lib/libdisplacer-rs/Cargo.toml`.

Add a path dependency to a sibling crate’s `Cargo.toml`.

```toml
[dependencies]
displacer = { path = "../exec-displacer/lib/libdisplacer-rs" }
```

```rust
use displacer::{BuiltinTheme, Color, Displacer};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut context = Displacer::acquire()?;
    context.set_theme(BuiltinTheme::Clay);
    let mut canvas = context.create_canvas(320, 200)?;
    canvas.clear(Color::from_hex(context.current_palette().page));
    canvas.fill_rect(20.0, 20.0, 120.0, 40.0, Color::from_hex(0xf2661a));
    assert_eq!(canvas.pixels_argb8888().len(), 320 * 200);
    Ok(())
}
```

The wrapper keeps one active context and its native objects on a single
thread because the native theme and compatibility font use process-wide state.
Use the C API for the full widget set.

## Design and platform coverage

- [Clay](spec/themes/clay.md) is the native default. [Mystic](spec/themes/mystic.md)
  and [Execute](spec/themes/execute.md) also have native palettes.
  [Clay Light](spec/themes/clay-light.md) is available on the web only.
- Both widget libraries include [audio controls](spec/components/audio.md)
  such as knobs, faders, meters, and XY pads. The application supplies audio
  processing and meter values.
- The [token files](spec/tokens) and libraries are maintained separately.
  Check the [porting matrix](PORTING.md) for implementation differences and
  the [Figma notes](spec/figma/README.md) for token export support.

## Contributing and license

[Contributing](CONTRIBUTING.md) covers development and the rolling
[repository version](VERSION). Package compatibility versions are independent.
See [Contributors](CONTRIBUTORS.md) and [Security](SECURITY.md).

Displacer is available under the [MIT License](LICENSE).
[Third-party notices](THIRD_PARTY_NOTICES.md) apply to bundled materials.

[Enterprise licensing and support](mailto:admin@executesoftware.com)

## Source package

[Package Displacer with Djinn](docs/djinn.md).
