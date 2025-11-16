# Adafruit Metro M4 GPT

A comprehensive collection of Arduino sketches demonstrating advanced features of the Adafruit Metro M4 (SAMD51 microcontroller), with a focus on cryptography, randomness, signal processing, and secure communications.

## Overview

This repository showcases the powerful capabilities of the SAMD51 microcontroller through practical implementations of:
- **True Random Number Generation (TRNG)** - Hardware-based entropy source
- **FFT Analysis** - Fast Fourier Transform for signal processing
- **Cryptographic Operations** - TRANSEC key exchange and secure communications
- **Complexity Analysis** - Kolmogorov Complexity estimation
- **Statistical Modeling** - Monte Carlo integration and Hidden Markov Models
- **Real-Time Operations** - RTC-based timing and scheduling

## Architecture Overview

```mermaid
graph TB
    subgraph "SAMD51 Microcontroller Core"
        TRNG[TRNG Module<br/>Hardware RNG]
        RTC[RTC Module<br/>Real-Time Clock]
        ICM[ICM Module<br/>Integrity Check Monitor]
        SPI[SPI Module<br/>Communication]
        FFT_HW[DSP Engine]
    end

    subgraph "Application Layer"
        RandGen[Random String<br/>Generators]
        Crypto[Cryptographic<br/>Operations]
        Analysis[Signal Analysis<br/>& FFT]
        Stats[Statistical<br/>Models]
    end

    subgraph "Security Features"
        KeyEx[TRANSEC<br/>Key Exchange]
        FHSS[Frequency Hopping<br/>Spread Spectrum]
        HashOps[Hashing<br/>Operations]
    end

    TRNG --> RandGen
    TRNG --> Crypto
    TRNG --> KeyEx
    RTC --> Stats
    SPI --> KeyEx
    FFT_HW --> Analysis
    ICM --> HashOps
    RandGen --> Stats
    Crypto --> FHSS

    style TRNG fill:#ff9999
    style Crypto fill:#99ccff
    style Analysis fill:#99ff99
    style Stats fill:#ffcc99
```

## Feature Categories

```mermaid
mindmap
  root((Metro M4<br/>Features))
    Random Number Generation
      TRNG Hardware
      Pseudorandom Generators
      Seeded Generators
      Random Strings
      Random Pseudowords
    Cryptography & Security
      TRANSEC Key Exchange
      Master/Slave Architecture
      FHSS Communications
      Hash Operations
      ICM Integration
    Signal Processing
      FFT Analysis
      FFT Benchmarking
      Frequency Analysis
      Random Data FFT
    Complexity Analysis
      Kolmogorov Complexity
      Chain Rule Estimation
      Randomness Testing
      Compression Analysis
    Statistical Models
      Monte Carlo Integration
      Hidden Markov Models
      Weather Prediction
      Pi Estimation
    Real-Time Operations
      RTC Configuration
      User-Set Time
      Scheduled Tasks
      Event Timing
```

## TRNG Workflow

The hardware True Random Number Generator provides high-quality entropy for all cryptographic operations:

```mermaid
flowchart LR
    subgraph "Initialization"
        A[Start] --> B[Enable APBC Clock]
        B --> C[Enable TRNG Module]
    end

    subgraph "Random Number Generation"
        C --> D{TRNG Ready?}
        D -->|No| E[Wait for INTFLAG]
        E --> D
        D -->|Yes| F[Read TRNG->DATA]
    end

    subgraph "Applications"
        F --> G[Generate Keys]
        F --> H[Create Random Strings]
        F --> I[Seed Algorithms]
        F --> J[Statistical Analysis]
    end

    G --> K[32-byte TRANSEC Keys]
    H --> L[Alphanumeric Strings]
    H --> M[Pseudowords]
    I --> N[Monte Carlo Sims]
    J --> O[Complexity Analysis]

    style C fill:#ff9999
    style F fill:#ffcc99
    style K fill:#99ccff
    style L fill:#99ff99
    style M fill:#99ff99
```

## TRANSEC Key Exchange Protocol

Secure key exchange between master and slave devices using SPI:

```mermaid
sequenceDiagram
    participant M as Master Device
    participant TRNG as TRNG Module
    participant SPI as SPI Bus
    participant S as Slave Device

    Note over M,S: Initialization Phase
    M->>TRNG: Enable TRNG
    activate TRNG
    S->>S: Enable TRNG
    S->>SPI: Configure as Slave

    Note over M,S: Key Generation Phase
    M->>TRNG: Generate 32 bytes
    TRNG-->>M: Random Key Data
    deactivate TRNG
    M->>M: Store in TRANSECKey[]

    Note over M,S: Key Exchange Phase
    M->>SPI: digitalWrite(SS, LOW)
    activate SPI
    M->>SPI: SPI.transfer(Key, 32)
    SPI-->>S: Transfer 32 bytes
    S->>S: Store received key
    M->>SPI: digitalWrite(SS, HIGH)
    deactivate SPI

    Note over M,S: Verification Phase
    M->>M: Log "Key Sent"
    S->>S: Log "Key Received"

    Note over M,S: Secure Communication Ready
```

## Random Data Generation Pipeline

```mermaid
flowchart TD
    A[User Request] --> B{Generation Type?}

    B -->|Number| C[Random Number]
    B -->|String| D[Random String]
    B -->|Pseudoword| E[Pseudoword]

    C --> C1[Define Range<br/>MIN to MAX]
    C1 --> C2[get_trng mod range]
    C2 --> C3[Add MIN offset]

    D --> D1[Define Length<br/>5 to 15 chars]
    D1 --> D2{Character Type Loop}
    D2 --> D3[get_trng mod 62]
    D3 --> D4{Value Range?}
    D4 -->|0-9| D5[Digit 0-9]
    D4 -->|10-35| D6[Uppercase A-Z]
    D4 -->|36-61| D7[Lowercase a-z]
    D5 --> D8[Append to String]
    D6 --> D8
    D7 --> D8
    D8 --> D9{Length Met?}
    D9 -->|No| D2
    D9 -->|Yes| D10[Complete String]

    E --> E1[Define Length<br/>5 to 15 chars]
    E1 --> E2{Position Loop}
    E2 --> E3{Even Position?}
    E3 -->|Yes| E4[Select Consonant<br/>21 options]
    E3 -->|No| E5[Select Vowel<br/>5 options]
    E4 --> E6[Append to Word]
    E5 --> E6
    E6 --> E7{Length Met?}
    E7 -->|No| E2
    E7 -->|Yes| E8[Complete Pseudoword]

    C3 --> F[Output to Serial]
    D10 --> G[Calculate Complexity]
    E8 --> G
    G --> H[Kolmogorov Estimate]
    H --> F

    style C fill:#ffcccc
    style D fill:#ccffcc
    style E fill:#ccccff
    style G fill:#ffffcc
```

## Kolmogorov Complexity Estimation

```mermaid
flowchart TD
    A[Input String] --> B[Calculate Length n]
    B --> C{n <= 1?}
    C -->|Yes| D[Return n]
    C -->|No| E[Initialize complexity = 0]

    E --> F[Process first character<br/>substring 0,1]
    F --> G[Add simple complexity]

    G --> H[Loop i = 1 to n]
    H --> I[Create substring:<br/>char i + substring 0,i]
    I --> J[Calculate simple complexity]
    J --> K[Add to total]

    K --> L{More characters?}
    L -->|Yes| H
    L -->|No| M[Return total complexity]

    subgraph "Simple Complexity Algorithm"
        N[Input substring] --> O[Initialize compressed string]
        O --> P[Count = 1]
        P --> Q{Scan characters}
        Q --> R{Same as next?}
        R -->|Yes| S[Increment count]
        S --> Q
        R -->|No| T[Append char to compressed]
        T --> U{Count > 1?}
        U -->|Yes| V[Append count number]
        U -->|No| W[Continue]
        V --> W
        W --> X{More chars?}
        X -->|Yes| Q
        X -->|No| Y[Return compressed.length]
    end

    J -.Uses.-> N

    style A fill:#e1f5ff
    style M fill:#c8e6c9
    style Y fill:#fff9c4
```

## FFT Analysis Workflow

```mermaid
flowchart LR
    subgraph "Data Acquisition"
        A[Random/Signal Input] --> B[Sample Buffer<br/>N points]
        B --> C[Windowing Function<br/>Optional]
    end

    subgraph "FFT Processing"
        C --> D[FFT Algorithm<br/>Time → Frequency]
        D --> E[Compute Magnitude]
        E --> F[Frequency Bins]
    end

    subgraph "Analysis"
        F --> G[Peak Detection]
        F --> H[Power Spectrum]
        F --> I[Frequency Distribution]

        G --> J[Identify Dominant<br/>Frequencies]
        H --> K[Energy Analysis]
        I --> L[Randomness Test]
    end

    subgraph "Benchmarking"
        D --> M[Measure Execution Time]
        M --> N[Calculate Throughput]
        N --> O[Performance Metrics]
    end

    style D fill:#ff9999
    style J fill:#99ccff
    style K fill:#99ff99
    style O fill:#ffcc99
```

## Hardware Features Map

```mermaid
graph LR
    subgraph "SAMD51 Peripherals"
        direction TB
        A[TRNG<br/>True Random<br/>Number Gen]
        B[RTC<br/>Real-Time<br/>Counter]
        C[ICM<br/>Integrity Check<br/>Monitor]
        D[GMAC<br/>Ethernet<br/>MAC]
        E[EVSYS<br/>Event<br/>System]
        F[SPI<br/>Serial<br/>Peripheral]
    end

    subgraph "Demonstrated Features"
        direction TB
        G[TRNG ✓<br/>Multiple Examples]
        H[RTC ✓<br/>User Config]
        I[ICM ○<br/>Via Hash Ops]
        J[SPI ✓<br/>Key Exchange]
    end

    subgraph "Future Expansion"
        direction TB
        K[GMAC<br/>Network Ops]
        L[EVSYS<br/>Event Routing]
        M[DMA<br/>Memory Transfer]
    end

    A --> G
    B --> H
    C --> I
    F --> J
    D --> K
    E --> L

    style G fill:#90EE90
    style H fill:#90EE90
    style I fill:#FFD700
    style J fill:#90EE90
    style K fill:#FFB6C1
    style L fill:#FFB6C1
    style M fill:#FFB6C1
```

## Repository Structure

```
Adafruit_Metro_M4_GPT/
├── README.md                    # This file
├── LICENSE                      # MIT License
├── CONTRIBUTING.md              # Contribution guidelines
├── .gitignore                   # Git ignore rules
├── examples/                    # Arduino example sketches
│   ├── random-generation/       # TRNG and random number examples
│   ├── signal-processing/       # FFT and signal analysis
│   ├── security-crypto/         # Cryptographic operations
│   ├── complexity-analysis/     # Kolmogorov complexity
│   ├── statistical-models/      # Monte Carlo, HMM, etc.
│   └── rtc/                     # Real-time clock examples
└── docs/                        # Documentation and notes
```

## Examples by Category

### Random Number Generation
**Location:** `examples/random-generation/`

- `SAMD51_TRNG_Demo.ino` - Basic TRNG demonstration
- `RandomCodeWordsGenerator.ino` - Generate random code words
- `SeededRandomCodeWordsGenwHash.ino` - Seeded generator with hashing
- `SeededRandomCodeWordsGeneratorWithInfo.ino` - Enhanced seeded generator
- `RandNum_Str_Pseudowrd.ino` - Combined number and string generation
- `RanStringPseudwrdGen_MetroM4.ino` - Pseudoword generator
- `RandSizeStrPseudoGen_M4.ino` - Variable-size string generator
- `RandStrngPsudwrdGen_Metro4KolgComp.ino` - With Kolmogorov complexity
- `CustRanNumPsudwordGen_MetroM4_Simple.ino` - Simplified custom generator
- `RandPseudwrdGen_MetroM4_Simple.ino` - Basic pseudoword generator
- `Rand_Num_Char_String.ino` - Random number and character strings

### FFT & Signal Processing
**Location:** `examples/signal-processing/`

- `Metro_M4_FFT_simple.ino` - Basic FFT implementation
- `Metro_M4_FFTrand.ino` - FFT on random data
- `MetroM4_FFTBenchmarking.ino` - Performance benchmarking
- `TRNG_FFT_AnalysisSLOW.ino` - Detailed FFT analysis

### Security & Communications
**Location:** `examples/security-crypto/`

- `Master_TRANSEC_Key_Exchange.ino` - Master device for key exchange
- `Slave_TRANSEC_Key_Exchange.ino` - Slave device for key exchange
- `FHSS_TRANSEC_SAMD51_SPI.ino` - Frequency hopping spread spectrum

### Complexity Analysis
**Location:** `examples/complexity-analysis/`

- `TRNG_ChainRuleKolmogorovComplexity.ino` - Chain rule complexity estimation
- `TRNG_Randomness_and_Complexity.ino` - Randomness testing suite

### Statistical Models
**Location:** `examples/statistical-models/`

- `MonteCarloIntegration_PiEstimation.ino` - Pi estimation using Monte Carlo
- `HiddenMarkovModel_WeatherPrediction.ino` - Weather prediction model

### Real-Time Clock
**Location:** `examples/rtc/`

- `RTC_UserSet_SAMD51.ino` - User-configurable RTC

## Documentation
**Location:** `docs/`

- `SAMD51_Metro_Ideas.txt` - Comprehensive diagnostic program ideas
- `GPT4_FFT_notes.txt` - FFT implementation notes
- `FHSS_TRANSEC.txt` - TRANSEC protocol documentation
- `SAMD51_Evader.txt` - Advanced concepts
- `RTCZero_noSAMD51.txt` - RTC library compatibility notes
- `RandSizeStrPseudoGen_M4.txt` - Random string generator notes

## Getting Started

### Hardware Requirements
- Adafruit Metro M4 (SAMD51 microcontroller)
- USB cable for programming and serial communication
- (Optional) Second Metro M4 for TRANSEC key exchange demos

### Software Requirements
- Arduino IDE 1.8.x or later
- Adafruit SAMD Boards package
- Arduino SAMD Boards package

### Installation
1. Install the Arduino IDE
2. Add Adafruit board support via Board Manager
3. Select "Adafruit Metro M4" from Tools > Board menu
4. Clone this repository
   ```bash
   git clone https://github.com/danindiana/Adafruit_Metro_M4_GPT.git
   ```
5. Navigate to the appropriate example category in `examples/`
6. Open any `.ino` file in Arduino IDE
7. Upload to your Metro M4

**Note:** Examples are organized by category. Browse the `examples/` folder to find sketches related to your area of interest.

### Quick Start Example
```cpp
// Enable TRNG
MCLK->APBCMASK.bit.TRNG_ = 1;
TRNG->CTRLA.bit.ENABLE = 1;

// Get random number
uint32_t get_trng() {
  while ((TRNG->INTFLAG.reg & TRNG_INTFLAG_MASK) == 0);
  return (TRNG->DATA.reg);
}
```

## Key Concepts

### True Random Number Generator (TRNG)
The SAMD51's hardware TRNG provides genuine random numbers derived from physical entropy sources, making it suitable for cryptographic applications. Unlike pseudorandom number generators, the TRNG output is truly unpredictable.

### TRANSEC (Transmission Security)
TRANSEC refers to securing transmissions from interception and exploitation by adversaries. This project demonstrates key exchange protocols using the TRNG for generating cryptographically secure keys.

### Kolmogorov Complexity
A measure of the computational resources needed to specify an object. In this context, we estimate the complexity of generated strings to assess their randomness and information content.

### FFT (Fast Fourier Transform)
A powerful algorithm for analyzing frequency components in signals. Used here to analyze the spectral properties of random data and verify the quality of the TRNG output.

## Security Considerations

- The TRNG provides cryptographically secure random numbers suitable for key generation
- TRANSEC key exchange should be performed over physically secure channels
- Hash operations use the hardware ICM module for integrity verification
- All examples are educational; consult security experts for production deployments

## Performance Notes

- TRNG generation rate: ~1-2 μs per 32-bit value
- FFT performance varies with buffer size; benchmarking tools included
- SPI communication for key exchange: ~1-2 Mbps typical
- Real-time operations leverage hardware RTC for precise timing

## Contributing

This is an educational repository demonstrating SAMD51 capabilities. Feel free to:
- Submit issues for bugs or questions
- Propose new examples showcasing additional features
- Share optimization techniques
- Document additional use cases

## License

These examples are provided as educational material. Check individual file headers for specific licensing information.

## Acknowledgments

- Adafruit for the excellent Metro M4 board and documentation
- Arduino community for libraries and support
- Contributors to cryptographic and statistical methods demonstrated here

## References

- [SAMD51 Datasheet](https://www.microchip.com/en-us/product/ATSAMD51J19A)
- [Adafruit Metro M4 Guide](https://learn.adafruit.com/adafruit-metro-m4-express-featuring-atsamd51)
- [TRNG Application Notes](https://www.microchip.com/)
- [Kolmogorov Complexity Theory](https://en.wikipedia.org/wiki/Kolmogorov_complexity)

---

**Note**: This repository is part of ongoing research into microcontroller-based cryptography and randomness generation. All code is provided for educational purposes.
