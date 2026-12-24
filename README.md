# valk-sdl

[SDL3](https://libsdl.org) bindings for [Valk](https://valk-lang.dev).

Provides safe, idiomatic, high-performance Valk wrappers for SDL3 windows, displays, 2D rendering, SDL3 GPU (Vulkan/Metal/D3D12), CPU surfaces, events, keyboard/mouse/touch/gamepad/joystick/haptic/sensor input, text input, custom cursors, rich clipboard & primary selection, native file dialogs, system tray icons, message boxes, audio devices/streams/WAV, camera capture, properties, and storage.

See [docs/api.md](docs/api.md) (and [docs/api-full.md](docs/api-full.md)) for the complete API reference.

## Requirements

Valk 0.9.1+. Prebuilt SDL3 3.4.20 libraries are bundled directly in `libs/<target>/`:
- `linux-x64`, `linux-arm64`: static `libSDL3.a` (glibc 2.27+, runtime `dlopen` for X11/Wayland/OpenGL/Vulkan — single self-contained binary).
- `win-x64`: static `SDL3.lib` + Win32 import stubs (single self-contained `.exe`, no `SDL3.dll`).
- `macos-x64`, `macos-arm64`: universal `libSDL3.dylib`.

Install with bundled libraries enabled:

```sh
vman install github.com/0xlorenz/valk-sdl --libs
```

Or add `"libs": true` on the `sdl` entry in your project's `valk.json`. To regenerate the bundled libraries from source, run `./scripts/build-libs.sh`.

## Features

- **Core, System & Storage**: `init`/`was_init`, `set_app_metadata`, hints with priorities & reset, high-precision timers (`delay_precise`), platform/CPU/RAM/SIMD queries, `get_power_info`, `get_preferred_locales`, filesystem paths (`get_base_path`, `get_pref_path`, `get_user_folder`), typed `Properties`, and `Storage` (title/user/file containers).
- **Windows & Displays**: `Window.create`, `create_with_renderer`, `create_with_properties`, `create_popup`, `from_id`, `get_windows`, HiDPI scaling (`display_scale`, `pixel_density`, `size_in_pixels`), borderless hit-testing (`set_hit_test`), aspect ratio, safe area, opacity, always-on-top, mouse/keyboard grab & confinement rect, taskbar progress state, fullscreen display modes & orientations, screensaver control, `get_system_theme`, `open_url`.
- **2D Rendering & Surfaces**: `Renderer` (including `create_software`, `create_with_properties`, `debug_text`, `render_texture_affine`, custom blend modes via `compose_custom_blend_mode`), render targets, rotated/tiled/9-grid blitting, viewports, clip rects, logical presentation, indexed triangle geometry with bounds checking, pixel readback (`read_pixels_rgba_into`), and CPU `Surface` (`from_rgba`, `load_bmp`, `from_bmp_bytes`, `save_bmp`, `convert`, `duplicate`, `scale`, `flip`, `blit*`, `fill_rect*`, pixel read/write, color key, `lock`).
- **SDL3 GPU API**: Safe wrappers for `GpuDevice` (`create`, `create_with_properties`, `wait_fences`, debug names), `GpuShader`, `GpuGraphicsPipeline`, `GpuComputePipeline`, `GpuBuffer`, `GpuTransferBuffer` (bounds-checked `write_bytes`/`write_slice`/`read_bytes_into`/`read_slice_into` and zero-copy `map_bytes`), `GpuTexture`, `GpuSampler`, `GpuCommandBuffer` (uniform structs/bytes, mipmaps, blits, debug groups), `GpuRenderPass` (indirect draws, blend constants, stencil ref), `GpuComputePass`, and `GpuCopyPass` (typed upload/download/copy helpers).
- **Events & Input**: Type-safe `Event` extractors (`as_key`, `as_button`, `as_text`, `as_drop`, `as_user`, `as_touch_finger`, `as_sensor`, `as_gamepad_*`, `as_joy_*`, `as_clipboard`, `as_camera_device`), zero-alloc `text_bytes()`/`data_bytes()`, `peep_events`, event filtering/flushing, keycode/scancode conversion, touch device queries, system/color/monochrome custom `Cursor`s, `Gamepad` (rumble, trigger rumble, LED, gyro/accel sensors, touchpads), `Joystick`, `Haptic`, and `Sensor`.
- **Desktop & Multimedia**: Plain & MIME-typed clipboard (`set_clipboard_data`, `get_clipboard_data_into`, primary selection), native OS file/folder pickers, system tray icons & menus (`Tray`, `TrayMenu`, `TrayEntry`), simple & custom-button message boxes (`show_message_box`), `AudioDevice` + `AudioStream` (device enumeration, multi-stream mixing, resampling, pitch/frequency ratio, `load_wav`/`load_wav_bytes`, `mix_audio`), and `Camera` frame capture.

## Ergonomic vs. High-Performance APIs

`valk-sdl` offers both simple high-level APIs and safe zero-copy / batched / buffer-reusing counterparts:

| Task | Simple API | High-Performance / Zero-Copy API |
|---|---|---|
| Event loop | `poll_event() ?Event`, `wait_event() ?Event` | `poll_event_into(&ev)`, `poll_events_into(buf)` |
| Streaming textures | `tex.update(pixels, pitch, rect)` | `tex.lock(rect)` -> `lock.pixels()` (`local mut &[u8]`) |
| 2D primitives | `fill_rect`, `draw_rect`, `draw_line`, `draw_point` | `fill_rects`, `draw_rects`, `draw_lines`, `draw_points` |
| Pixel readback | `ren.read_pixels(rect)` -> `Surface` | `ren.read_pixels_rgba_into(out, rect)` |
| Surface pixels | `Surface.from_rgba(w, h, rgba)` | `surf.lock()` -> `lock.pixels()`, `surf.copy_pixels_into(out)` |
| Keyboard polling | `is_scancode_pressed(scancode)` | `get_keyboard_state()` (`local &[bool]`) |
| Clipboard data | `get_clipboard_data(mime)` -> `?Array[u8]` | `get_clipboard_data_into(mime, out)` -> `?uint` |
| Audio capture | `AudioStream.open_default_recording(spec)` | `stream.get_data_into(out)`, `put_data_f32(samples)` |
| GPU transfers | `tb.write_slice(verts)` / `tb.read_bytes_into(dst)` | `tb.map_bytes(cycle)` -> `map.bytes()` (`local mut &[u8]`) |

All APIs validate handles, integer overflow, slice bounds, and geometry indices before calling into C.

## Example

```rust
use sdl

fn main() {
    sdl.init(sdl.INIT_VIDEO) ! exit(1)
    defer { sdl.quit() }

    let win = sdl.Window.create("Hello SDL3", 800, 500, sdl.WINDOW_RESIZABLE) ! exit(1)
    defer { win.destroy() }

    let ren = sdl.Renderer.create(win) ! exit(1)
    defer { ren.destroy() }
    let vsync_ok = ren.set_vsync(1)

    let running = true
    let ev = sdl.Event{}
    while running {
        while sdl.poll_event_into(&ev) {
            if ev.type == sdl.EVENT_QUIT : running = false
            let key = ev.as_key()
            if isset(key) && key.down && key.key == sdl.SDLK_ESCAPE : running = false
        }
        ren.set_draw_color(18, 22, 32, 255)
        ren.clear()
        ren.set_draw_color(79, 143, 247, 255)
        ren.fill_rect(.{ x: 100, y: 100, w: 200, h: 120 })
        ren.present()
        if !vsync_ok : sdl.delay(16)
    }
}
```

## Development

```sh
make test
make lint
make example
make docs
```

## License

[MIT](LICENSE). The bundled SDL3 libraries keep their [zlib license](libs/SDL3-LICENSE.txt).
