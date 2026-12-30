# Oxidized Shards

Rust port of **Soul Shards** by ShadwDrgn.

## Installing

Install `oxidized_shards` from the **Horizon Launcher** Mods browser or download the latest `.hmod` release from [`JonathanLStoff/rekkit` releases](https://github.com/JonathanLStoff/rekkit/releases/tag/oxidized_shards) and place it in `horizon-native-mods/`.

## Building from Source

This repository is mounted as a submodule at `mods/oxidized_shards` inside [`JonathanLStoff/rekkit`](https://github.com/JonathanLStoff/rekkit) (which provides the shared `rekkit_core`, `rekkit_hooks`, and `horizon` workspace crates):

```bash
git clone --recurse-submodules https://github.com/JonathanLStoff/rekkit.git
cd rekkit
make hooks-cargo MOD=oxidized_shards ARGS="test"
python scripts/package_hooks.py oxidized_shards
```

## License

Distributed under `MIT`. See [LICENSE](LICENSE).
