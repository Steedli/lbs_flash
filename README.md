# LBS Flash - Bluetooth LED Button Service with Flash Storage

A Bluetooth Low Energy peripheral example based on the LED Button Service (LBS) with added flash storage functionality for nRF54L15.

## Overview

This project extends the standard LBS example with:
- Internal flash read/write operations
- NRFX Timer integration
- nRF54L15 compatibility

## Branches

- `main` - Original version
- `lbs-flash-v3.1.0` - Compatible with nRF Connect SDK v3.1.0

## Getting Started

### Prerequisites

- nRF Connect SDK v3.1.0
- nRF54L15DK development board

### Clone and Switch to v3.1.0 Branch

```bash
# Clone the repository
git clone https://github.com/Steedli/lbs_flash.git
cd lbs_flash

# Switch to v3.1.0 compatible branch
git checkout lbs-flash-v3.1.0
```

### Build

```bash
# Navigate to the project directory
cd lbs_flash

# Build for nRF54L15DK
west build -b nrf54l15dk/nrf54l15/cpuapp
```

### Flash

```bash
west flash
```

## Changes in v3.1.0 Branch

- Fixed `NRFX_TIMER_INSTANCE` macro usage (direct instance number instead of `NRF_TIMER_INST_GET`)
- Updated IRQ handler to use `nrfx_timer_20_irq_handler` for TIMER20
- Compatible with NCS v3.1.0 nrfx driver API changes

## Features

- Bluetooth LE LED Button Service
- Flash memory operations
- Timer-based events
- nRF54L15 platform support

## License

See LICENSE file for details.
