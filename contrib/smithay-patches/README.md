# niri-rtx: Smithay patches

This branch builds against a local Smithay at `../smithay` (see `Cargo.toml`).
To recreate it:

```sh
git clone https://github.com/Smithay/smithay.git ../smithay
cd ../smithay
git checkout -b niri-rtx 54cf9c10fe214066f2e69f43784aafde0d921682
git am ../niri/contrib/smithay-patches/*.patch
```

- 0001: `DeferCrossGpuCopy` surface marker (unused by niri so far) + a CPU wait
  after cross-device shadow copies (reverted again in 0003).
- 0002: pad cross-device shadow buffers to 64 px so NVIDIA reads Intel-made
  linear buffers correctly (fixes scrambled windows on RTX-composited outputs).
