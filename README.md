# Race Engine Sound Studio

A standalone Windows application for designing and simulating racing-engine audio in real time.

## Project goals

- Independent combustion, intake, exhaust, turbo, mechanical, transmission, engine-braking, and backfire layers
- Per-channel volume, frequency, resonance, drive, mute, and solo controls
- Dynamic response to RPM, throttle, engine load, torque, gear, and boost
- Editable response curves, JSON presets, dyno testing, and WAV export

## Current status

Initial architecture and implementation planning. The application will use C++ and JUCE for its standalone interface and real-time audio engine.

## Planned signal flow

```text
Vehicle / dyno input
        |
        v
Engine and drivetrain state
        |
        v
Combustion | Intake | Exhaust | Turbo | Mechanical | Transmission
        |
        v
Per-layer DSP and mixer
        |
        v
Master processing and audio output
```

## Engine Sim attribution

This project is informed by and may incorporate MIT-licensed concepts or code from [ange-yaghi/engine-sim](https://github.com/ange-yaghi/engine-sim). The original copyright and MIT permission notice must be retained for reused substantial portions.

Engine Sim describes itself as an audio-focused real-time simulation and not a scientific engineering or tuning tool. Race Engine Sound Studio follows the same limitation.

## License

MIT. See [LICENSE](LICENSE).
