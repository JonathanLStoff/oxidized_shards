# Oxidized Shards

Collect the souls of the mobs you kill in a shard, then put it in a soul cage to make a spawner.

## Screenshots

![01_blocks_showcase](screenshots/01_blocks_showcase.jpg)
![02_creative_inventory](screenshots/02_creative_inventory.png)

## Installing

Install `oxidized_shards` from the **Horizon Launcher** Mods browser or download the latest `.hmod` release from [Releases](https://github.com/JonathanLStoff/oxidized_shards/releases/latest) and place it in `horizon-native-mods/`.

## Building from Source

This repository is mounted as a submodule at `mods/oxidized_shards` inside [`JonathanLStoff/rekkit`](https://github.com/JonathanLStoff/rekkit) (which provides the shared `rekkit_core`, `rekkit_hooks`, and `horizon` workspace crates):

```bash
git clone --recurse-submodules https://github.com/JonathanLStoff/rekkit.git
cd rekkit
make hooks-cargo MOD=oxidized_shards ARGS="test"
python scripts/package_hooks.py oxidized_shards
```

## Contributors

- **Taylor Gratzer** ([@Nickardson](https://github.com/Nickardson))
- **Jonathan Stoff** ([@JonathanLStoff](https://github.com/JonathanLStoff))

Built as part of [`JonathanLStoff/rekkit`](https://github.com/JonathanLStoff/rekkit). See [CONTRIBUTORS.md](CONTRIBUTORS.md) for full credits.

## License

Distributed under `MIT`. See [LICENSE](LICENSE).
