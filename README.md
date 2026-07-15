# SVPWM Visualizer and Validation Tool

> Personal engineering project currently under development.

This project provides a Python-based implementation and visualization of
Space Vector Pulse Width Modulation for a two-level, three-phase inverter.

The tool will also generate reference test vectors for validating an embedded
SVPWM implementation running on a TI C2000 microcontroller.

## Planned Features

- SVPWM sector detection
- Active-vector timing calculations
- Zero-vector timing calculation
- Three-phase duty-cycle generation
- Space-vector diagram
- PWM waveform visualization
- Modulation-index analysis
- Python-to-embedded-C result comparison
- CSV test-vector generation

## Development Status

The initial mathematical implementation is currently under development.

## Planned Technologies

- Python
- NumPy
- Matplotlib
- Embedded C
- Optional Streamlit interface
