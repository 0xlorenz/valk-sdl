# valk-sdl

Safe, idiomatic [SDL3](https://libsdl.org) bindings for [Valk](https://valk-lang.dev) — windows, 2D rendering, SDL3 GPU, input, audio, and desktop integration with prebuilt libraries bundled.

**[Documentation](https://0xlorenz.github.io/valk-sdl/) · [Step-by-Step Guide](https://0xlorenz.github.io/valk-sdl/tutorial.html) · [Examples](https://0xlorenz.github.io/valk-sdl/gallery.html) · [API Reference](docs/api.md)**

![valk-sdl 2D software renderer preview](site/images/sdl2d-preview.png)

## Requirements & install

Requires Valk `0.12.0` or newer. Prebuilt SDL3 `3.4.20` libraries are bundled directly in `libs/<target>/`:
- `linux-x64`, `linux-arm64`: static `libSDL3.a` (glibc 2.27+, runtime `dlopen` for X11/Wayland/OpenGL/Vulkan — single self-contained binary).
- `win-x64`: static `SDL3.lib` + Win32 import stubs (single self-contained `.exe`, no `SDL3.dll`).
- `macos-x64`, `macos-arm64`: universal `libSDL3.dylib`.

```sh
vman install github.com/0xlorenz/valk-sdl --libs
```

Or add `"libs": true` on the `sdl` entry in your project's `valk.json`. To rebuild the bundled libraries from source, run `./scripts/build-libs.sh`.

## Quick start

```rust
use sdl

fn main() {
    sdl.init(sdl.INIT_VIDEO) ! exit(1)
    defer { sdl.quit() }

    let win = sdl.Window.create("Hello SDL3", 800, 500, sdl.WINDOW_RESIZABLE | sdl.WINDOW_HIGH_PIXEL_DENSITY) ! exit(1)
    defer { win.destroy() }

    let ren = sdl.Renderer.create(win) ! exit(1)
    defer { ren.destroy() }
    let vsync_ok = ren.set_vsync(1)

    let running = true
    let ev = sdl.Event{}
    while running {
        while sdl.poll_event_into(&ev) {
            if ev.type == sdl.EVENT_QUIT || ev.type == sdl.EVENT_WINDOW_CLOSE_REQUESTED : running = false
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

Want to build up from a first window to textures, audio, timers, and the SDL3 GPU API? Follow the **[Step-by-Step Guide](https://0xlorenz.github.io/valk-sdl/tutorial.html)**.

## Highlights

- **Windows & HiDPI displays** — `Window.create_with_renderer`, property-based creation, `display_scale` / `size_in_pixels`, borderless `set_hit_test`, taskbar progress, display modes, and system theme queries.
- **2D rendering & CPU surfaces** — Hardware & software `Renderer`, batched rects/lines/points, bounds-checked indexed `geometry()`, rotated/tiled/9-grid/affine blits, render targets, pixel readback, and `Surface` BMP/RGBA helpers.
- **Modern SDL3 GPU API** — Safe wrappers for `GpuDevice` (Vulkan/Metal/D3D12), shaders, graphics & compute pipelines, buffers, bounds-checked & zero-copy mapped transfer buffers, command buffers, debug groups, and fences.
- **Type-safe events & rich input** — Optional `Event` extractors (`as_key`, `as_motion`, `as_button`, `as_text`, `as_drop`, `as_user`, `as_gamepad_*`), zero-alloc batch polling, custom `Cursor`s, `Gamepad` (rumble/LED/gyro), `Joystick`, `Haptic`, `Sensor`, and touch.
- **Audio & camera** — `AudioDevice` + `AudioStream` multi-stream mixing, on-the-fly resampling & pitch control, `load_wav` / `load_wav_bytes`, in-place `mix_audio`, and `Camera` frame capture.
- **Desktop & system utilities** — Plain & MIME-typed clipboard, native OS file/folder dialogs, system `Tray` menus, custom message boxes, high-precision timers (`delay_precise`), typed `Properties`, and `Storage`.

<details>
<summary><strong>Ergonomic vs. high-performance APIs</strong></summary>

`valk-sdl` offers both simple high-level APIs and safe zero-copy, batched, or buffer-reusing counterparts. All APIs validate handles, integer overflow, slice bounds, and geometry indices before calling into C.

| Task | Simple API | High-Performance / Zero-Copy API |
| :--- | :--- | :--- |
| Event loop | `poll_event() ?Event`, `wait_event() ?Event` | `poll_event_into(&ev)`, `poll_events_into(buf)` |
| Streaming textures | `tex.update(pixels, pitch, rect)` | `tex.lock(rect)` -> `lock.pixels()` (`local mut &[u8]`) |
| 2D primitives | `fill_rect`, `draw_rect`, `draw_line`, `draw_point` | `fill_rects`, `draw_rects`, `draw_lines`, `draw_points` |
| Pixel readback | `ren.read_pixels(rect)` -> `Surface` | `ren.read_pixels_rgba_into(out, rect)` |
| Surface pixels | `Surface.from_rgba(w, h, rgba)` | `surf.lock()` -> `lock.pixels()`, `surf.copy_pixels_into(out)` |
| Keyboard polling | `is_scancode_pressed(scancode)` | `get_keyboard_state()` (`local &[bool]`) |
| Clipboard data | `get_clipboard_data(mime)` -> `?Array[u8]` | `get_clipboard_data_into(mime, out)` -> `?uint` |
| Audio capture | `AudioStream.open_default_recording(spec)` | `stream.get_data_into(out)`, `put_data_f32(samples)` |
| GPU transfers | `tb.write_slice(verts)` / `tb.read_bytes_into(dst)` | `tb.map_bytes(cycle)` -> `map.bytes()` (`local mut &[u8]`) |

</details>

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
