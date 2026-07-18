# Per-Title Compatibility Log

Device: OPPO Reno14 F (Snapdragon 6 Gen 1 / Adreno 710)

| Game | API/Engine | Tool | Result | Notes |
|---|---|---|---|---|
| Mafia (2002) | DX8 | Winlator | 50–60 FPS | Requires d3d8to9.dll wrapper; disable FSAA in Setup.exe |
| Battlefield: Bad Company 2 | DX9 | GameHub | Stable | Runs on default settings |
| COD MW2 (iw4sp) | DX9 | Winlator | Playable | Runs on Winlator + Vortek; fails on GameHub due to xattr limitations |
| Battlefield 3 | DX11 | Winlator | 15–20 FPS | Marginal |
| Need for Speed: The Run | DX11 | Winlator | 15–20 FPS | Marginal |
| GTA IV | DX9 | Winlator | 10–15 FPS | Vortek + `commandline.txt` optimizations + `-availablevidmem 256`; GameHub unsuitable (fewer Wine control options) |
| Company of Heroes | DX9 | Winlator (Cmod, adreno-fix) | ~52 FPS avg | DXVK 1.10.3 more stable than 2.3.1; CPU-bound (Box64 AI translation), not GPU |
| Sleeping Dogs: Definitive Edition | DX11 | Winlator | Marginal | 64-bit build preferred over 32-bit (DllMain deadlock risk on this hardware) |
| The Saboteur | DX9 | — | Strong candidate | Low demands, not yet fully tested |
| Stray | DX12/UE4 (VKD3D-Proton) | Winlator | Unstable | Optimization attempts caused crashes; revert to defaults |
| Max Payne 2 | DX8 | — | Unrunnable | DllMain deadlock on ARM |
| NFS Most Wanted (2005, Black Edition) | — | GameHub | Under investigation | Settings being tested |
| Total Overdose | — | — | In progress | Part of current testing batch |
| Trine 2 | — | — | In progress | Part of current testing batch |
| Half-Life 2 | — | — | Planned | Next candidate to isolate lighting pipeline vs scene complexity bottleneck |

## Compatibility Tiers
- **Confirmed**: consistently playable at acceptable FPS
- **Marginal**: runs but with significant FPS/stability compromise
- **Unrunnable**: fails to launch or crashes due to architecture-level issue