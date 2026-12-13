# Zenoclone

A VST3 audio plugin for Windows that emulates analog multi-effect units inspired by JAM Pedals Zenotron.

## 🎸 About

Zenoclone is a free, open-source DSP research project by ABSoft that provides digital models of:

- **TubeDreamer** - Overdrive/distortion effect
- **Waterfall** - Stereo analog chorus  
- **Delay Llama** - Analog delay with repeats

> **Disclaimer:** Zenoclone is not affiliated with, endorsed by, or sponsored by JAM Pedals. All trademarks are used for identification purposes only.

## 📥 Download

### Latest Release
- **Version:** 0.0.2
- **Platform:** Windows 10+ (x64 recommended)
- **Format:** VST3

[Download v0.0.2](https://github.com/andreabardi/zenoclone/releases/download/0.0.2/Zenoclone-0.0.2-Win64-Setup.exe)

## 🏗️ Build Instructions

```powershell
# Clone the repository
git clone https://github.com/andreabardi/zenoclone.git
cd zenoclone

# Build (requires Visual Studio 2026, CMake, Ninja)
.\scripts\build.ps1 -Configuration Release -Test
```

📚 Documentation
- User Guide - How to use Zenoclone in your DAW
- DSP Models - Technical details of the algorithms
- FAQ - Common questions and troubleshooting
🤝 Contributing
We welcome testing, feedback, and contributions! Please open an issue first to discuss major changes.
📄 License
GNU AGPLv3 - see LICENSE for details. See NOTICE for trademark information.

---

# User Guide

## Installation

1. Download the installer from the [Releases](https://github.com/andreabardi/zenoclone/releases) page
2. Run `Zenoclone-0.0.2-Win64-Setup.exe` as administrator
3. The plugin will be installed to `C:\Program Files\Common Files\VST3\`

## Using Zenoclone

### Basic Operation

| Control | Function |
|---------|----------|
| **DL** | Delay Llama - Enable/disable delay |
| **WF** | Waterfall - Enable/disable chorus |
| **TD** | TubeDreamer - Enable/disable overdrive |
| **TAP** | 3 quick taps = set delay time, hold = increase feedback |
| **HG/F** | Short press toggle High Gain, long press (>500ms) toggle Filter Mod |
| **Rear & Trimmers** | Access extended controls |

### Factory Presets

1. Load/Save button - Browse and select factory presets
2. 32 presets included covering various musical styles

### Rear Panel Controls (accessible via Rear & Trimmers button)

- **Load/Save** - Save/Load preset files (.zenoclone)
- **Oversampling** - Audio quality setting (1x, 2x, 4x)
- **Expression** - MIDI CC mapping for real-time control
- **MIDI Learn** - Assign any CC to any parameter
- **Trimmer Controls** - Input/Output trim, output DC, etc.

## MIDI Control

### MIDI Learn
1. Open Rear Panel → MIDI Learn
2. Move the controller you want to assign
3. The parameter will be linked to that CC number

### CC Mapping Table
| Parameter | Default CC |
|-----------|------------|
| Delay Time | - |
| Delay Feedback | - |
| Waterfall Rate | - |
| Waterfall Depth | - |
| TubeDreamer Gain | - |
| Output Trim | - |

## Troubleshooting

### Plugin doesn't appear in DAW
- Restart your DAW after installation
- Check that VST3 folder is correctly scanned
- Verify installation in `C:\Program Files\Common Files\VST3\Zenoclone.vst3`

### No audio/no signal
- Ensure at least one effect is enabled (DL, WF, or TD)
- Check input/output levels in rear panel trimmers

### High CPU usage
- Try disabling unused effects
- Set oversampling to 1x in rear panel
- Monitor single-core CPU usage (target <5% at 44.1/48 kHz)

## System Requirements

- **OS:** Windows 10 version 1607 or later
- **Processor:** SSE2 support recommended
- **RAM:** 50 MB minimum
- **DAW:** Any VST3-compatible host
3. FAQ
# Frequently Asked Questions

## General

**Q: Is Zenoclone free?**
A: Yes! Zenoclone is completely free and open-source (AGPLv3). No registration or payment required.

**Q: Can I use it for commercial recordings?**
A: Yes. The AGPLv3 license allows commercial use as long as you provide source code or written offer when distributing your own software that includes Zenoclone.

**Q: Is ABSoft officially connected to JAM Pedals?**
A: No. ABSoft is not affiliated with, endorsed by, or sponsored by JAM Pedals. We use their trademarks only to identify what our DSP models are inspired by.

## Installation

**Q: Do I need Visual Studio to use the plugin?**
A: No. Visual Studio is only needed for building from source. The pre-compiled installer (`Zenoclone-0.0.2-Win64-Setup.exe`) works on any compatible Windows system.

**Q: Why only VST3 format?**
A: VST3 is the current standard. VST2 is deprecated. AU and AAX formats would require macOS/Windows development environments.

## DSP & Audio

**Q: Does it sound like the real Zenotron?**
A: Our models are inspired by the Zenotron's topology but are not calibrated against hardware. They're designed to capture the "spirit" of the effects, not be sonically identical.

**Q: What sample rates are supported?**
A: 44.1, 48, 88.2, 96, and 192 kHz. Higher rates may introduce overhead.

**Q: Why does CPU usage vary?**
A: CPU depends on active effects, block size, and sample rate. Expected: ~2-4% single-core at 48 kHz with 512-buffer.

## MIDI

**Q: How do I map a MIDI controller?**
A: Open Rear Panel → MIDI Learn → move your controller knob/fader. The CC number will be displayed.

**Q: Can I use expression pedals?**
A: Yes, once mapped via the Rear Panel settings.

## Development

**Q: Can I contribute to the code?**
A: Absolutely! See CONTRIBUTING.md for guidelines. We welcome bug reports, performance improvements, and new features.

**Q: Why is the repository private?**
A: Currently it's public as of this release. Previously it was private during development.
4. Contributing
# Contributing to Zenoclone

Thank you for your interest in contributing!

## How to Contribute

### Reporting Issues

Use the [GitHub Issues](https://github.com/andreabardi/zenoclone/issues) page to report:
- Bugs
- Feature requests
- Documentation errors
- Build issues

### Code Contributions

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Run tests: `.\scripts\build.ps1 -Configuration Release -Test`
5. Submit a Pull Request

### Testing

We rely on community testing! When testing:
- Verify audio quality at different sample rates (44.1, 48, 96 kHz)
- Check CPU usage with various effect combinations
- Test MIDI Learn functionality
- Verify preset loading/saving

## Development Environment

- **OS:** Windows 10/11
- **Compiler:** Visual Studio 2026 Community (MSVC 19.52+)
- **Build System:** CMake + Ninja
- **Framework:** JUCE 9.0.7 (AGPLv3)

## Coding Standards

- Follow existing code style
- Maintain zero heap allocations in audio callback (debug verified)
- Keep CPU usage below 5% single-core at 48 kHz
- Ensure bit-exact audio after changes (test with `--compare-reference`)
- Thread-safe MIDI notifications via timer (100Hz), not audio callback

## Pull Request Guidelines

1. Fill out the PR template completely
2. Include test results if changing DSP
3. Document any API changes
4. Ensure all CI checks pass
