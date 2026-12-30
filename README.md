# DLSS Neural Rendering runtimes

Versions of `nvngx_dlssnr.dll` 310.9.16 for use with
[OptiScaler-F5](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass). OptiScaler-F5 does not include this file,
and Neural Rendering does not run without it.

## Which one

- **RTX 50:** 310.9.16 NVIDIA.
- **RTX 40:** 310.9.16 ShortFuse. The V7 and V8 versions do not run on RTX 40.
- **RTX 20 / 30:** 310.9.16 ShortFuse works. V7 and V8 are faster alternatives; try both and keep the one you like.

| Version | Cards | What it is | SHA-256 of the DLL |
|---|---|---|---|
| [310.9.16 NVIDIA](https://github.com/janblade/dlssnr-runtimes/releases/download/310.9.16/nvngx_dlssnr_310.9.16-nvidia.zip) | RTX 50 | NVIDIA's original file, with its valid signature. | `2BC19BC09A7B89DD44F73E2AC0108FCC586E2154BDD0830F242F4F040E28789F` |
| [310.9.16 ShortFuse](https://github.com/janblade/dlssnr-runtimes/releases/download/310.9.16/nvngx_dlssnr_310.9.16-shortfuse.zip) | RTX 20 / 30 / 40 | NVIDIA's model plus GPU programs that RTX 20, 30 and 40 cards can run. Made by ShortFuse. | `CDFA6C1EC784867182164C7836F324F087B5C9F374D0C9FE46F54999FEABF3ED` |
| [V7](https://github.com/janblade/dlssnr-runtimes/releases/download/310.9.16/nvngx_dlssnr_v7.zip) | RTX 20 / 30 | Faster FP16 programs, with INT8 for one heavy part of the network. | `30B6B599DBC593E5F9A8A0DDB2EDAC6F2F15AD0EAA967CD6BB0AB6BB224825C3` |
| [V7b](https://github.com/janblade/dlssnr-runtimes/releases/download/310.9.16/nvngx_dlssnr_v7b.zip) | RTX 20 / 30 | V7 with a different register setting for RTX 30. On RTX 20 it is the same as V7. | `8CB485975A3205945CFBA3C267CB4B02EE1313352E2822CFDC536544E6810A08` |
| [V7c](https://github.com/janblade/dlssnr-runtimes/releases/download/310.9.16/nvngx_dlssnr_v7c.zip) | RTX 30 | V7b with one more register setting for RTX 30. Not tested on an RTX 30 card yet. | `656519F3695FB64DB16395D8E4D6745EBA718ECC8E9D25E2C3C7F15A5AAD9612` |
| [V8](https://github.com/janblade/dlssnr-runtimes/releases/download/310.9.16/nvngx_dlssnr_v8.zip) | RTX 20 / 30 | Faster FP16 programs in the whole network, no INT8. | `B5046907FB80E90926C6AA275B48DC7FFB81CFA05D46380DDC66C72692D777BA` |
| [V8b](https://github.com/janblade/dlssnr-runtimes/releases/download/310.9.16/nvngx_dlssnr_v8b.zip) | RTX 20 / 30 | V8 with a different register setting for RTX 30. On RTX 20 it is the same as V8. | `E92CB312684E4C5F34D34DBBC7510AA83F57218C4AC101FE1B4D505E5D268F59` |
| [V8c](https://github.com/janblade/dlssnr-runtimes/releases/download/310.9.16/nvngx_dlssnr_v8c.zip) | RTX 30 | V8b with one more register setting for RTX 30. Not tested on an RTX 30 card yet. | `7DAB2C44B3EC923EE7EE664F7C05C97C76838F2D3DFD179FA192926384E24088` |

## Install

1. Close the game.
2. Unzip `nvngx_dlssnr.dll` into the folder with the game's .exe, next to OptiScaler-F5.
3. Check the file if you like: `Get-FileHash .\nvngx_dlssnr.dll -Algorithm SHA256`

Do not use it in online games with anti-cheat.

## Kernel files: wilsjo2's nvfp4 folder

A backup copy of the `nvfp4` folder from wilsjo2's OptiScaler NR v0.10.3.3. OptiScaler-F5 needs it for the kernel sets
NVFP4 (RTX 50), NVFP4 A+B (RTX 50), INT8 (RTX 30+) and FP8 (RTX 30+). INT8 (RTX 20) does not need it.

| File | Size | SHA-256 of the zip |
|---|---|---|
| [wilsjo2-nvfp4-v0.10.3.3.zip](https://github.com/janblade/dlssnr-runtimes/releases/download/nvfp4-v0.10.3.3/wilsjo2-nvfp4-v0.10.3.3.zip) | 988 MB, 1.8 GB unpacked | `4973914B11EAC62BCDE1557E1B732A20B1BCD52605409377A2CFAFFD0CA96B1C` |
| [wilsjo2-source-v0.10.3.3.zip](https://github.com/janblade/dlssnr-runtimes/releases/download/nvfp4-v0.10.3.3/wilsjo2-source-v0.10.3.3.zip) | 46 MB | `92D1C3D710845E895879B07461BF22C23199256981B651AB8999647C3B2ABF5F` |

Close the game and unzip the first file into the folder with the game's .exe. The files go to `OptiScaler\nvfp4`.

Made by wilsjo2 ([OptiScaler-DLSSNR-PreSR-Multipass](https://github.com/wilsjo2/OptiScaler-DLSSNR-PreSR-Multipass),
GPL-3.0), files unchanged. Please get it from there while it is up. It also holds network weights converted from
NVIDIA's model, which remain under NVIDIA's copyright.

## Good to know

- Only "310.9.16 NVIDIA" is NVIDIA's unchanged, signed file. All others are modified, so Windows shows no valid NVIDIA
  signature for them. Compare the SHA-256 above.
- `nvngx_dlssnr.dll` is NVIDIA's work and remains under NVIDIA's copyright. This is an unofficial collection, not made,
  supported or approved by NVIDIA.
- The cross-generation build is by ShortFuse ([openNR](https://github.com/clshortfuse/openNR)). V7 and V8 use openNR's
  methods.
- Rights holders: open an issue here and the file in question will be taken down.
- `runtimes.json` lists the same files for programs.
