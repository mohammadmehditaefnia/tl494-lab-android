# TL494 Lab v1.0.0 (Android App — Offline Capacitor Build)

100% offline Android app for the Texas Instruments **TL494** PWM Controller IC (`SLVS074J`), featuring:
- **Live 3-Channel Oscilloscope Simulator** (`CT` sawtooth, `Q1`/`Q2` Push-Pull & Single-Ended outputs, `DTC` + 110 mV offset, `FEEDBACK`, and animated Soft-Start demo)
- **4 Engineering Calculators** (Oscillator `RT`/`CT` forward & reverse with E24 suggestions, Dead-Time & Soft-Start, Error Amp Voltage Divider & Current-Limit Shunt, Package Thermal & Junction Temperature)
- **5 Interactive Datasheet Charts** (Oscillator Freq vs `RT`/`CT`, Duty Cycle vs `DTC`, Package Thermal Derating, `V_CE(sat)` vs `I_C`, Error Amp Open-Loop Gain Bode)
- **Interactive 16-Pin Explorer** & **Searchable Datasheet Tables + Practical Guide**
- **Bilingual English (`EN`) & Natural Persian RTL (`فا`)**

## Build APK Automatically via GitHub Actions

```bash
git init
git add .
git commit -m "Release TL494 Lab v1.0.0"
git branch -M main
git remote add origin https://github.com/mohammadmehditaefnia/tl494-lab-android.git
git push -u origin main
git tag v1.0.0
git push origin v1.0.0
```

Download `TL494-Lab-v1.0.0.apk` from the **Actions** tab or **Releases** page on GitHub.
