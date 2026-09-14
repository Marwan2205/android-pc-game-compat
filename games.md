# Per-Title Compatibility Log

Device: OPPO Reno14 F (Snapdragon 6 Gen 1 / Adreno 710)

| Game | API/Engine | Tool | Result | Notes |
|---|---|---|---|---|
| Mafia (2002) | DX8 | Winlator | 50–60 FPS | Requires d3d8to9.dll wrapper; disable FSAA in Setup.exe |
| Battlefield: Bad Company 2 | DX9 | GameHub | Stable | Runs on default settings |
| COD MW2 (iw4sp) | DX9 | Winlator | Playable | Runs on Winlator + Vortek; fails on GameHub due to xattr limitations |
| GTA IV | DX9 | Winlator | 10–15 FPS | Vortek + `commandline.txt` optimizations + `-availablevidmem 256`; GameHub unsuitable (fewer Wine control options) |
| Company of Heroes | DX9 | Winlator (Cmod, adreno-fix) | 20–30 FPS | DXVK 1.10.3 more stable than 2.3.1; CPU-bound (Box64 AI translation), not GPU |
| NFS Most Wanted (2005, Black Edition) | — | GameHub | 40–50 FPS | Highest settings, shadows set to medium |
| Total Overdose | — | Gamehub | ~80 FPS | Unstable — thermal throttling after extended play |
| Trine 2 | — | Gamehub | ~20 FPS | Low confidence in this figure, needs re-verification |
| Stray | DX12/UE4 (VKD3D-Proton) | Winlator | Unstable | Optimization attempts caused crashes; revert to defaults |
| Max Payne 2 | DX8 | — | Unrunnable | DllMain deadlock on ARM |
| Battlefield 3 | DX11 | — | Not yet tested | — |
| Need for Speed: The Run | DX11 | — | Not yet tested | — |
| Sleeping Dogs: Definitive Edition | DX11 | — | Not yet tested | — |
| The Saboteur | DX9 | — | Not yet tested | — |
| Half-Life 2 | — | — | Planned | Next candidate to isolate lighting pipeline vs scene complexity bottleneck |

## Compatibility Tiers
- **Confirmed**: consistently playable at acceptable FPS
- **Unstable**: runs but with reliability issues (crashes, thermal throttling)
- **Not yet tested**: not run on this hardware
- **Unrunnable**: fails to launch or crashes due to architecture-level issue