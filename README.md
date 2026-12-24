
# Software-Defined Radio Simulation & Signal Analysis Platform

**Java Desktop Application | MATLAB Integration | Digital Signal Processing | Telecommunications Engineering**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square)
![SDR](https://img.shields.io/badge/Software--Defined_Radio-2563EB?style=flat-square)
![Signal Processing](https://img.shields.io/badge/Signal_Processing-0D9488?style=flat-square)

## Project Overview

A desktop-based engineering application designed for the simulation, visualization and performance analysis of digital communication systems.

The platform combines a Java Swing graphical interface with MATLAB's numerical computing and signal processing capabilities through the MATLAB Engine API.

It provides an interactive environment for investigating modulation techniques, communication channel conditions and signal quality metrics.

The project demonstrates the integration of software development, telecommunications engineering, numerical modelling and data visualization.

## Key Features

- Interactive desktop graphical user interface
- Java and MATLAB integration
- Digital modulation and demodulation
- Communication channel simulation
- Configurable signal and channel parameters
- Signal quality and performance analysis
- Graphical visualization of simulation results
- CSV and MAT data export
- Experimental SDR hardware integration

## Supported Modulation Techniques

| Technique | Type |
|---|---|
| BPSK | Binary Phase Shift Keying |
| QPSK | Quadrature Phase Shift Keying |
| 8PSK | Phase Shift Keying |
| 16-QAM | Quadrature Amplitude Modulation |
| 64-QAM | Quadrature Amplitude Modulation |
| 256-QAM | Quadrature Amplitude Modulation |

## Communication Channel Models

| Channel | Purpose |
|---|---|
| AWGN | Additive white Gaussian noise |
| Rayleigh | Fading channel modelling |
| Rician | Fading with a dominant propagation component |
| Impulse | Impulsive interference modelling |
| Combined | Combined channel impairments |

## System Architecture

```mermaid
flowchart TD
    A[Java Swing User Interface]
    A --> B[Simulation Parameters]
    B --> C[MATLAB Engine API]
    C --> D[Signal Generation]
    D --> E[Digital Modulation]
    E --> F[Communication Channel]
    F --> G[Signal Processing and Demodulation]
    G --> H[Performance Analysis]
    H --> I[BER, EVM and SNR]
    H --> J[Signal Visualization]
    H --> K[CSV and MAT Export]
    I --> A
    J --> A
```

## Performance Metrics

### Bit Error Rate — BER

Measures the proportion of incorrectly received bits relative to the number of transmitted bits compared.

### Error Vector Magnitude — EVM

Evaluates the deviation between received symbols and their reference constellation points.

### Signal-to-Noise Ratio — SNR

Characterizes signal quality relative to noise and residual error.

## Data Visualization

The simulation engine generates:

- Constellation diagrams
- Eye diagrams
- Signal power spectra
- BER versus SNR curves
- Communication channel comparison charts

Numerical results are exported for further analysis and visualization.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java | Application logic and graphical interface |
| Java Swing | Desktop user interface |
| MATLAB | Mathematical modelling and signal processing |
| MATLAB Engine API | Java–MATLAB communication |
| IntelliJ IDEA | Development environment |
| Git & GitHub | Source code and version control |
| CSV & MAT | Numerical data export |

## Repository Structure

```text
SDR-Java-MATLAB/
├── src/
│   └── Main.java
├── matlab/
│   └── run_sdr_simulation_engine.m
├── .gitignore
└── README.md
```

The Java source handles application interaction, experiment configuration and result presentation. The MATLAB engine implements signal processing, simulation and data analysis.

## Getting Started

### Requirements

- Windows 10 or later (original development environment)
- JDK compatible with the installed MATLAB version
- MATLAB
- Communications Toolbox
- Signal Processing Toolbox
- MATLAB Engine API for Java
- IntelliJ IDEA or an equivalent development environment

### Installation

Clone the repository:

```bash
git clone https://github.com/aaaiigghht/SDR-Java-MATLAB.git
cd SDR-Java-MATLAB
```

1. Open the project in IntelliJ IDEA.
2. Configure the JDK and MATLAB Engine API dependencies.
3. Update the `matlabFolder` and `exportDir` paths in `Main.java` for your local environment.
4. Run `Main.java`.
5. Select Simulation Mode.
6. Configure the required modulation and channel parameters.
7. Launch the analysis.

For MATLAB integration guidance, refer to the official [MATLAB Engine API for Java documentation](https://www.mathworks.com/help/matlab/matlab-engine-api-for-java.html).

## Generated Output

| Output File | Description |
|---|---|
| summary.csv | Main performance metrics |
| constellation.png | Constellation visualization |
| spectrum.png | Signal spectrum |
| ber_vs_snr.png | BER performance curve |
| eye_diagram.png | Eye diagram |
| comparison_results.csv | Numerical comparison results |
| comparison_results.png | Comparison visualization |
| pluto_plus_link_engine_results.mat | Detailed MATLAB results |

## Engineering Focus

The project explores several areas of software and telecommunications engineering:

- Object-oriented programming
- Desktop application development
- Cross-language software integration
- Digital communication systems
- Numerical simulation
- Signal analysis and visualization
- Experimental hardware integration

## Project Status

This project was developed for academic engineering research.

The source code includes simulation functionality and an experimental SDR integration path. Hardware operation and simulation accuracy require further validation.

## Development Roadmap

- [ ] Portable path configuration
- [ ] Improved application architecture
- [ ] Automated build and dependency management
- [ ] Input validation and error handling
- [ ] Reproducible simulation tests
- [ ] Application screenshots and demonstration
- [ ] English-language graphical interface
- [ ] Verified SDR hardware integration

## Author

**Anna Mykhailyk**

Infocommunications Engineering and Programming  
Igor Sikorsky Kyiv Polytechnic Institute

Research interests: Software Engineering, Telecommunications, Artificial Intelligence and Digital Signal Processing.

[GitHub Profile](https://github.com/aaaiigghht)
