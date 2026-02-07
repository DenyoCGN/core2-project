# M5 Stack Core 2 - Hello World Project

A simple starter project for the M5 Stack Core 2 device using M5Unified library and PlatformIO.

## Features

- Display "Hello World" on the screen
- Button handling (A, B, C buttons)
- Touch screen input with visual feedback
- Speaker audio feedback

## Hardware

- **Device**: M5 Stack Core 2
- **Display**: 320x240 IPS touchscreen
- **Processor**: ESP32-D0WDQ6-V3
- **Memory**: 16MB Flash + 8MB PSRAM

## Getting Started

### Prerequisites

- PlatformIO extension installed in VSCode
- M5 Stack Core 2 connected via USB

### Build and Upload

1. Open this project in VSCode with PlatformIO extension
2. Click the PlatformIO icon in the sidebar
3. Click "Build" to compile the project
4. Click "Upload" to flash to your device
5. Click "Monitor" to view serial output

Or use the PlatformIO toolbar at the bottom of VSCode:
- ✓ (checkmark) - Build
- → (arrow) - Upload
- 🔌 (plug) - Serial Monitor

## Controls

- **Button A** (left): Changes text color to RED
- **Button B** (middle): Changes text color to GREEN
- **Button C** (right): Changes text color to BLUE
- **Touch Screen**: Draw yellow circles where you touch

## Libraries Used

- M5Unified - Unified library for M5Stack devices
- M5GFX - Graphics library for M5Stack

## Project Structure

```
core2-project/
├── platformio.ini      # PlatformIO configuration
├── src/
│   └── main.cpp        # Main application code
├── include/            # Header files
├── lib/                # Private libraries
└── test/               # Unit tests
```

## Next Steps

Modify [src/main.cpp](src/main.cpp) to create your own application!

Check out the M5Unified documentation: https://docs.m5stack.com/en/arduino/m5unified/
