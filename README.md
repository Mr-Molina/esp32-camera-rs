# esp32-camera-rs

Pure-Rust, `no_std`-compatible ESP32 camera driver library and fuzzing suite, extracted from `esp32-camera@79f4f03`.

## Workspace Crates

| Crate | Purpose |
| --- | --- |
| `esp32-cam-types` | Core pixel formats, frame sizes, error types, and shared camera data structures |
| `esp32-cam-sccb` | SCCB (I2C-compatible) sensor register bus abstraction over `embedded-hal` |
| `esp32-cam-sensors` | Camera sensor drivers (feature-gated; no drivers enabled by default) |
| `esp32-cam-conversions` | Pixel format conversion and JPEG validation/parsing/decoding routines |
| `esp32-cam-ll` | Low-level ESP32 I2S/LCD_CAM and DMA register/descriptor primitives |
| `esp32-cam-hal` | High-level hardware abstraction layer tying SCCB, sensors, and DMA capture together |

## Fuzzing

The `fuzz/` directory contains `cargo-fuzz` targets for `esp32-cam-conversions`:
- `parse_jpeg_dimensions`
- `validate_jpeg_frame`
- `decode_jpeg_to_rgb888`

## Verification

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo deny check
```

## License

Dual-licensed under Apache-2.0 or MIT (`Apache-2.0 OR MIT`).
