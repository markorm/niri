# Smithay patches for this fork

This branch builds against a local Smithay checkout at `../smithay` (see `Cargo.toml`): upstream
Smithay at the revision upstream niri pins, plus the patches in this directory. To recreate it:

```sh
git clone https://github.com/Smithay/smithay.git ../smithay
cd ../smithay
git checkout -b niri-rtx 54cf9c10fe214066f2e69f43784aafde0d921682
git am ../niri/contrib/smithay-patches/*.patch
```

To update an existing checkout, reset it to that revision and apply the patches again:

```sh
cd ../smithay
git checkout niri-rtx
git reset --hard 54cf9c10fe214066f2e69f43784aafde0d921682
git am ../niri/contrib/smithay-patches/*.patch
```

- 0001: pads shadow buffers that the multi-GPU renderer copies into for another GPU, so their
  row pitch is a multiple of 256 bytes. Without it, NVIDIA and AMD show Intel-rendered windows
  sheared (scrambled) on a monitor composited on the discrete GPU.
- 0002: `RendererSurfaceState::insert_texture`, used to give the primary renderer a copy of
  windows rendered on another GPU, so that screenshots and screencasts include them.
