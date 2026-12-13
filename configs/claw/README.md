# Claw (1997) configs

Per-file destinations on the Ally X (install dir `C:\Games\Claw\`):

| File | Destination | Notes |
|---|---|---|
| `dgVoodoo.conf` | `C:\Games\Claw\dgVoodoo.conf` | dgVoodoo 2 settings (defaults work; tune with `dgVoodooCpl.exe`) |
| `claw-registry-template.reg` | imported into the registry (admin) | the values ClawSetup writes; `<username>` is your Windows user name |
| `Copiar-Claw.bat` | anywhere on the desktop | copies the exe path for the Steam shortcut dialog |

The dgVoodoo x86 libraries (`DDraw.dll`, `D3DImm.dll`, `D3D8.dll`, `D3D9.dll`) come from the dgVoodoo 2 archive `MS\x86\` and go into `C:\Games\Claw\` too (link upstream, do not redistribute the binaries in public repos).

The No-CD `CLAW.EXE` and Patch 1.3 files live in the preservation item only, never in a public repo.
