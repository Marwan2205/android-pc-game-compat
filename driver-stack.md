# Driver Stack Findings

Testing environment: OPPO Reno14 F (Snapdragon 6 Gen 1 / Adreno 710), ColorOS, Android 16, non-rooted.

## Confirmed Stable Baseline
- **Vortek + DXVK 2.3.1-async**: confirmed stable baseline across most DX9/DX10 titles.

## Mesa Turnip
- Officially unsupported on Adreno 710, but works in practice for some DX9/DX10 titles via GameHub's System Driver.
- Incompatible with `iw4sp` (COD MW2) on this GPU.

## GameHub System Driver
- Does not expose Vortek by name, but "System Driver" may run it transparently.
- Lacks xattr support, which breaks some Wine directory structures.

## DXVK Version Notes
- DXVK 1.10.3 found more stable than 2.3.1 for CPU-bound titles (e.g. Company of Heroes), where Box64 translation of unit AI is the bottleneck, not GPU.

## Winlator vs GameHub — General Comparison
| Aspect | Winlator | GameHub |
|---|---|---|
| Vortek control | Explicit, more Wine control options | Implied via "System Driver", fewer options |
| xattr support | Yes | No — breaks some directory structures |
| Best for | Titles needing custom Wine flags/commandline tweaks | Simpler DX9 titles with default settings |