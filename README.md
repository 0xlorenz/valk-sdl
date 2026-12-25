# valk-sdl

Safe, zero-overhead [SDL3](https://libsdl.org) 3.4 bindings for [Valk](https://valk-lang.dev) — windows, 2D rendering, SDL3 GPU, input, audio streams, and desktop integration with prebuilt libraries bundled.

**[Documentation](https://0xlorenz.github.io/valk-sdl/) · [Subsystems](https://0xlorenz.github.io/valk-sdl/subsystems.html) · [Binding Conventions](https://0xlorenz.github.io/valk-sdl/bindings.html) · [API Reference](docs/api.md)**

![valk-sdl 2D software renderer preview](site/images/sdl2d-preview.png)

## Platform Setup & Install

Requires Valk `0.12.0` or newer. Install with `--libs` to link the prebuilt SDL3 `3.4.20` libraries bundled in `libs/<target>/` (no system SDL3 package required):

```sh
vman install github.com/0xlorenz/valk-sdl --libs
```

| Platform | Bundled Library (`--libs`) | System / Custom SDL3 Option |
| :--- | :--- | :--- |
| **Linux** (`linux-x64`, `linux-arm64`) | Static `libSDL3.a` (glibc 2.27+, runtime `dlopen` for X11/Wayland/OpenGL/Vulkan/audio — single self-contained binary) | Install `libsdl3-dev` / `sdl3` or pass `SDL_LIB=/path/to/lib` |
| **macOS** (`macos-x64`, `macos-arm64`) | Universal `libSDL3.dylib` (Apple Silicon + Intel) | `brew install sdl3` if linking against Homebrew |
| **Windows** (`win-x64`) | Static `SDL3.lib` + Win32 import stubs (standalone `.exe`, no `SDL3.dll`) | `vcpkg install sdl3` or custom CMake build |

Or enable `"libs": true` on the `sdl` dependency in your project's `valk.json`. To rebuild all bundled libraries from the pinned SDL3 source tarball, run `./scripts/build-libs.sh`.

## Minimal Window & Event Loop

```rust
use sdl

fn main() {
    sdl.init(sdl.INIT_VIDEO) ! {
        println("SDL init failed: " + E.message)
        exit(1)
    }
    defer { sdl.quit() }

    let flags = sdl.WINDOW_RESIZABLE | sdl.WINDOW_HIGH_PIXEL_DENSITY
    let win = sdl.Window.create("Hello SDL3", 800, 500, flags) ! {
        println("Window failed: " + E.message)
        exit(1)
    }
    defer { win.destroy() }

    let ren = sdl.Renderer.create(win) ! {
        println("Renderer failed: " + E.message)
        exit(1)
    }
    defer { ren.destroy() }
    let vsync_ok = ren.set_vsync(1)

    let running = true
    let ev = sdl.Event{}
    while running {
        while sdl.poll_event_into(&ev) {
            if ev.type == sdl.EVENT_QUIT || ev.type == sdl.EVENT_WINDOW_CLOSE_REQUESTED {
                running = false
            }
            let key = ev.as_key()
            if isset(key) && key.down && key.key == sdl.SDLK_ESCAPE : running = false
        }

        ren.set_draw_color(18, 22, 32, 255)
        ren.clear()
        ren.set_draw_color(79, 143, 247, 255)
        ren.fill_rect(.{ x: 120, y: 100, w: 560, h: 300 })
        ren.present()
        if !vsync_ok : sdl.delay(16)
    }
}
```

## How SDL3 Maps to Valk

`valk-sdl` keeps SDL3's subsystem model intact while translating C FFI hazards into Valk idioms — see [Binding Conventions](https://0xlorenz.github.io/valk-sdl/bindings.html) and [Subsystems](https://0xlorenz.github.io/valk-sdl/subsystems.html) for full guides:

- **`SDL_GetError()` → `!SdlError`** — Fallible calls throw `SdlError` with the captured `E.message` so failures compose cleanly with `!`.
- **Owning handles + `defer` cleanup** — `Window`, `Renderer`, `Texture`, `Surface`, `AudioStream`, `GpuDevice`, and friends pair with `defer destroy()` / `close()` / `release()`, guard against use-after-destroy and double-destroy, and expose `raw_handle()` for native interop.
- **C-ABI structs & tagged events** — `FRect`, `Vertex`, `AudioSpec`, and `Event` match SDL3's exact byte layout (`size_of` verified in tests); event payloads use type-checked extractors (`as_key`, `as_window`, `as_motion`, `as_gamepad_button`, `as_user`).
- **Zero-alloc hot paths & batching** — Pair ergonomic defaults with zero-copy counterparts: `poll_event_into(&ev)` / `poll_events_into(buf)`, batched `fill_rects` / `draw_lines` / bounds-checked `geometry()`, `Texture.lock()` → `local mut &[u8]`, `read_pixels_rgba_into(out)`, and `tb.map_bytes()` for SDL3 GPU transfers.
- **Headless CI testing** — Set `SDL_VIDEODRIVER=dummy` (or `sdl.set_hint(sdl.HINT_VIDEO_DRIVER, "dummy")`) and `Renderer.create_software(surface)` to test 2D rendering, events, and audio streams without a display server.

## Development

```sh
make test        # Run the headless test suite
make lint        # Lint src/ and tests/ with --deny-warnings
make example     # Build and run ./example
make docs        # Regenerate docs/api.md and docs/api-full.md
make site-serve  # Preview docs locally at http://localhost:8000
```

## License

[MIT](LICENSE). The bundled SDL3 libraries keep their [zlib license](libs/SDL3-LICENSE.txt).
