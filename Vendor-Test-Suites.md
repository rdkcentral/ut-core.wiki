# Vendor Test Suite (VTS)

## 1. Introduction

The Vendor Test Suite (VTS) is a comprehensive validation framework designed to verify the correctness, robustness, and compliance of vendor-layer implementations, including HAL interfaces and platform services.

VTS ensures that vendor-specific implementations meet expected specifications and behave reliably **before integration with upper layers**, enabling early issue detection and improved system stability.

VTS is not just a test suite — it acts as a **vendor validation platform** supporting development, integration, and acceptance workflows.

---

## 2. Why VTS?

Modern platforms involve multiple layers (HAL, vendor, middleware, applications), often developed independently. This introduces challenges such as:

- Late detection of integration issues  
- Inconsistent validation across vendors  
- Difficulty in isolating defects  
- Limited early-stage automation

### VTS addresses these challenges by:

- Enabling **early-stage (shift-left) validation**  
- Standardizing testing across vendors and platforms  
- Providing **repeatable and automated test execution**  
- Supporting **black-box testing** that validates purely against the specifications
- Enabling **Easy Integration and Certificate validation**

---

## 3. Key Capabilities

- Platform-agnostic architecture  
- Modular and extensible test design  
- YAML-driven test definitions  
- Integration with automation frameworks (RAFT)  
- Support for rack-based and desk-based testing  
- Scalable from unit testing to system validation  
- Future-ready (AI-assisted test generation, DevOps integration)

---

## 4. Who Should Use VTS?

### HAL Developers  
- Validate interface compliance  
- Perform parameter and boundary testing

### Vendors (SoC Providers)  
- Validate vendor layer implementations  
- Ensure platform compatibility and Interface Compliance

### Integrators  
- Validate multi-module interactions  
- Detect integration issues early

### QA / Product Teams  
- Perform layer-level validation  
- Perform Multi-layer (system) tests to validate the Vendor Layer functionalities.

### Where VTS Fits in Development Lifecycle

VTS supports validation across the complete vendor development lifecycle:

- **Development Stage**  
  Enables developers to validate HAL interfaces and module behavior early using L1 and L2 tests.

- **Module Integration Stage**  
  Detects issues when individual modules are combined, ensuring correct inter-module interactions.

- **Layer Integration Stage**  
  Validates that the vendor layer complies with specifications before integration with middleware and application layers.

- **System Integration Stage**  
  Uses L3 tests with external stimulus to validate real-world interactions and multi-module workflows.

- **QA / Acceptance Stage**  
  Supports system-level validation (L4), including performance, stability, and pre-compliance testing for release readiness.

---

## 5. VTS Test Levels  
### L1 – Component Function Test (API Validation)  
- Parameter validation (min/max/boundary)  
- Positive and negative testing  
- Error code validation  
- Ensures API compliance  
### L2 – Component Unit Testing  
- Functional validation of individual modules  
- No external stimulus  
- Validates: **State changes**, **Get/Set operations**, **Precondition checks**
### L3 – Integration / Functional Testing  
- Multi-module interaction  
- External stimulus involved  
- Black-box testing approach  
- Controlled via RAFT framework  
#### Examples:  
- HDMI hotplug with analyzer  
- CEC communication via adapter
- Audio Video Validation with Test-specific streams
### L4 – System Testing  
#### Comprehensive validation including:  
- Multi-layer interaction  
- Performance testing (CPU, memory, boot time)  
- Stability (stress testing)  
- Pre-compliance (power, behavior)  
### Additional Test Categories  
- Smoke Tests  
- Performance Tests  
- Stress Tests  
- Power Management Tests  

For more information, refer to [Test Levels](https://github.com/rdkcentral/ut-core/wiki/3.-Standards:-Levels-of-Test-for-Vendor-Layer)

---

## 6. VTS Architecture  
### 6.1 Layered Architecture

<img width="808" height="540" alt="VTSLayeredArch" src="https://github.com/user-attachments/assets/4f3d05b8-1619-4347-af97-8b80d5a12fa0" />

### 6.2 Execution Architecture 
 
<img width="1024" height="516" alt="VTSSetupArch" src="https://github.com/user-attachments/assets/83e831a8-c2ef-4d2c-a5b3-18f9d21b6d3f" />

**Host Side**  
- Python-based test control  
- RAFT framework  
- Test configuration & orchestration 
- Controls DUT and External devices

**Device Side (DUT)**  
- VTS runtime  
- UT Core (GTest / CUnit support)  
- Logging framework  

**External Infrastructure**  
- Rack-based devices (HDMI analyzer, CEC adapter, etc.)  
- Controlled via RAFT  

---

## 7. VTS Test Setup  
### Sample Setup
```mermaid
graph TD
    subgraph Host
        PC[Host PC / Python RAFT]
    end

    subgraph Connectivity
        Hub[USB/Serial Hub/WiFi]
    end

    subgraph Peripherals
        IR[RedRat IR]
        QD[Quantum Data]
        Plug[Smart Plug]
    end

    subgraph DUT
        Device[STB / TV]
    end

    %% Connections
    PC --> Hub
    Hub --> IR
    Hub --> QD
    Hub --> DUT
    
    IR -.->|IR Blast| Device
    Device ===>|HDMI Out| QD
    Plug --- |Power| Device
```
### Host Side  
- Python test framework  
- RAFT automation framework  
- Device control and logging  
### DUT Side  
- VTS runtime  
- UT Core framework  
- Vendor layer (HAL, drivers, OS)  
### External Devices 
- HDMI Analyzer  
- CEC Adapter   
- AV Amplifier  
- Power Controller  

---

## 7. Setup & Build Procedures
Refer [Build & Setup](https://github.com/rdkcentral/rdk-halif-aidl-unified-vts/blob/main/README.md)


&nbsp;

&nbsp;