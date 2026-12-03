# TL494 Lab v1.2.0 (Android App — Capacitor Build)

Android app for the Texas Instruments **TL494** PWM Controller IC (`SLVS074J`), featuring:
- **5 Interactive Pre-Built Circuits** (TI 5V/10A Buck, 12V→310V Push-Pull Inverter, ATX Half-Bridge 12V/15A, Lab Adjustable Buck PSU, DC Motor/LED PWM Driver) with clickable schematic components and instant calculation updates
- **4 Engineering Calculators** (Oscillator `RT`/`CT`, Dead-Time & Soft-Start, Error Amp Voltage/Current Shunt, Package Thermal & Junction Temperature)
- **5 Individual Interactive Datasheet Charts** — each in its own card with live probe sliders and touch/mouse scrubbing
- **Interactive 16-Pin Explorer** & **Searchable Datasheet Tables + Practical Guide**
- **Bilingual English (`EN`) & Natural Persian RTL (`فا`)** with `Inter`, `Vazirmatn`, and `JetBrains Mono` typography

## Update & Build APK via GitHub Actions

```bash
git add .
git commit -m "Release TL494 Lab v1.2.0: pre-built circuits, individual interactive charts, font fixes"
git push origin main
git tag v1.2.0
git push origin v1.2.0
```
