<div align="center">

<img src="docs/images/banner.svg" alt="Haptic Ear" width="100%">

# Haptic Ear

## ***"Do not make it louder. Make it felt."***

**A wearable that turns the direction of a sound into vibration.**<br>
Built for people with reduced hearing, and for anyone in a place too noisy to hear danger coming.

[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![platform: ESP32](https://img.shields.io/badge/platform-ESP32-e7352c?logo=espressif&logoColor=white)
![language: Arduino C++](https://img.shields.io/badge/language-Arduino%20C%2B%2B-00979d?logo=arduino&logoColor=white)
![simulation: MATLAB and Simulink](https://img.shields.io/badge/simulation-MATLAB%20and%20Simulink-e16737)
![connectivity: fully offline](https://img.shields.io/badge/connectivity-fully%20offline-2ea44f)
![awards: 2nd and 3rd prizes](https://img.shields.io/badge/awards-2nd%20and%203rd%20prizes-d4a017)

**[See it](#see-it)** · **[How it works](#how-it-works)** · **[Run it yourself](#run-it-yourself)**

<table>
  <tr>
    <td align="center" width="25%"><h3>🎤 Hear</h3><sub>MAX9814 microphones on each side</sub></td>
    <td align="center" width="25%"><h3>🎯 Locate</h3><sub>Compares sound energy to find left, right or ahead</sub></td>
    <td align="center" width="25%"><h3>🔇 Ignore noise</h3><sub>Learns the background level all the time</sub></td>
    <td align="center" width="25%"><h3>📳 Feel</h3><sub>Vibration on the matching side</sub></td>
  </tr>
</table>

> **A different approach:** hearing aids amplify everything, including the noise. Haptic Ear leaves your ears alone and
> tells your skin *where* the important sound is.

</div>

---

## Contents

[Achievements](#achievements) · [The problem](#the-problem) · [See it](#see-it) · [How it works](#how-it-works) · [Two firmware versions](#two-firmware-versions) · [Hardware](#hardware) · [Run it yourself](#run-it-yourself) · [Repository map](#repository-map) · [What is and is not verified](#what-is-and-is-not-verified) · [Where it could help](#where-it-could-help) · [What is next](#what-is-next) · [Tech stack](#tech-stack) · [Licence](#licence)

## Achievements

🥈 **2nd prize**, Visionova 24-hour hardware hackathon, Anurag University (2026), and Health-Tech domain winner<br>
🥉 **3rd prize**, Enable Ideathon, IIT Madras (2026)

## The problem

> [!IMPORTANT]
> In traffic, knowing **where** a horn comes from matters more than hearing it louder. People with partial hearing loss often
> struggle to tell direction, to pick alarms out of noise, and to react in time.

Amplifying sound adds mental load, works poorly in noise and still does not give a clear direction.

## See it

<table>
  <tr>
    <td width="50%"><a href="assets/prototype_image.jpeg"><img src="assets/prototype_image.jpeg" alt="Breadboard prototype with ESP32, microphones and coin vibration motors"></a><br><sub><b>The prototype.</b> ESP32, microphones and coin motors on a breadboard.</sub></td>
    <td width="50%"><a href="assets/circuit_schematic.jpeg"><img src="assets/circuit_schematic.jpeg" alt="Hand-drawn circuit diagram"></a><br><sub><b>The circuit.</b> Two microphones, two motor drivers, boosted supply.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><a href="simulation/matlabsimulationplots.png"><img src="simulation/matlabsimulationplots.png" alt="MATLAB plots comparing the baseline and the adaptive system" width="100%"></a><br><sub><b>The simulation.</b> A fixed threshold against the adaptive one, on synthetic horn, voice, noise and a glitch.</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    M([Microphones]) --> A[ESP32 ADC]
    A --> P[Peak over 10 ms]
    P --> S[Fast average<br/>signal]
    P --> N[Slow average<br/>noise floor]
    S --> E[Energy =<br/>signal − noise]
    N --> E
    E --> C{Above the gate<br/>4 times in a row?}
    C -->|no| Q([Silent])
    C -->|yes| D{Which side<br/>is stronger?}
    D --> L([Left motor])
    D --> B([Both: ahead])
    D --> R([Right motor])
```

## Two firmware versions

| | `haptic_ear_code/` (simpler, matches the schematic) | `ArduinoCode.ino` (TinyML) |
|---|---|---|
| **Microphones** | 2: left GPIO 34, right GPIO 35 | 3: left GPIO 34, centre GPIO 35, right GPIO 32 |
| **Motors** | 2: left GPIO 25, right GPIO 27 | 4: GPIO 25, 26, 27 and 14 |
| **Decision** | Adaptive noise floor and direction rules | Same idea of direction, scaled by a TensorFlow Lite model |
| **Sound types** | None; reacts to energy | Vehicle, alarm or noise |
| **False alarms** | Must persist for 4 readings; at least 120 ms on | Confidence above 0.6 to change urgency |
| **Library** | None | EloquentTinyML |

**In the simpler version:** if the two sides are within 90 units, both motors run, meaning *ahead*. Otherwise the stronger
side vibrates. Strength maps to PWM 90 to 220.

**In the TinyML version:** the model output sets how strong the vibration is.

| Sound | Strength |
|---|---|
| 🚨 Alarm | 100% |
| 🚗 Vehicle | 70% |
| 🌫️ Noise | 30% |
| Not sure | 20% |

## Hardware

| Part | Role |
|---|---|
| ESP32 | Sampling, decisions and PWM |
| MAX9814 microphone modules | Sound input with automatic gain |
| Coin vibration motors | Feedback |
| 2N2222 transistors, or logic-level MOSFETs | Motor drivers |
| Flyback diodes | Protect the drivers |
| Li-ion battery, charger and boost converter | Portable power, with a separate motor rail to keep noise out of the ADC |

More drawings: [Tinkercad circuit](assets/circuit_tinkercad.pdf) · [project PDF](assets/HAPTIC%20EAR%20%281%29.pdf) · [Simulink block diagram](simulation/simulinkblockdiag.pdf)

## Run it yourself

**Hardware**

1. Wire the circuit from [the schematic](assets/circuit_schematic.jpeg).
2. Open `firmware/haptic_ear_code/haptic_ear_code.ino` and flash it. It uses `ledcAttach`, so you need the ESP32 board package **3.x**.
3. Keep quiet for the first two seconds while it measures the microphone bias.
4. Clap on one side. The Serial Monitor at 115200 shows the energy and PWM for each side.

For the TinyML version, install **EloquentTinyML** and put `model.h` next to `ArduinoCode.ino` in a folder named `ArduinoCode`.

**Simulation**

Run `simulation/haptic_ear_3mic_full_simulation.m` in MATLAB (Signal Processing Toolbox). It prints the alert counts for both systems and draws the plots above.

## Repository map

| Path | What is in it |
|---|---|
| `firmware/haptic_ear_code/` | Two-microphone firmware |
| `firmware/ArduinoCode.ino`, `model.h` | Three-microphone firmware with the TinyML model |
| `simulation/haptic_ear_3mic_full_simulation.m` | Baseline against adaptive system |
| `simulation/googlesim.m` | Introductory horn and noise simulation |
| `simulation/simulinkHE.slx` | Simulink model |
| `assets/` | Photos, schematic and PDFs |

## What is and is not verified

| Piece | Status |
|---|---|
| Prototype | Built on a breadboard (photo above) |
| Fewer false alerts | Shown in **MATLAB simulation on synthetic sound**, not in real traffic |
| TinyML model | Included; its training data and accuracy are not in this repository |
| TinyML features | Computed from loudness across microphones, not from a true frequency spectrum |
| Front and back | The TinyML version drives front and rear motors the same, so it does not separate them yet |
| User testing | None documented here |

## Where it could help

Assistive wearables · pedestrians in traffic · noisy workplaces · teaching and research

## What is next

- [ ] Rear microphone for full 360° awareness
- [ ] Vibration patterns personal to each user
- [ ] Phone app for settings
- [ ] Compact custom PCB

## Tech stack

ESP32 · Arduino C++ · TensorFlow Lite Micro (EloquentTinyML) · MAX9814 · MATLAB · Simulink

## Licence

[MIT](LICENSE).
