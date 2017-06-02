# How to with build with emscripten ?

```
EMMAKEN_CFLAGS="-s USE_SDL=2" cargo build --target=asmjs-unknown-emscripten --release --verbose
```