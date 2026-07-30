# MeshWave

<div align="center">
  <img src="https://via.placeholder.com/1000x300/1e1e2e/ffffff?text=MeshWave" alt="MeshWave Banner">
  <br>
  <strong>Reliable offline emergency communication system for disaster situations.</strong>
  <br>
  <br>
  
  [![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
  [![Kotlin](https://img.shields.io/badge/Kotlin-0095D5?style=for-the-badge&logo=kotlin&logoColor=white)](#)
  [![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](#)
  [![LoRa](https://img.shields.io/badge/LoRa-000000?style=for-the-badge&logo=semtech&logoColor=white)](#)
  [![BLE](https://img.shields.io/badge/Bluetooth_LE-0082FC?style=for-the-badge&logo=bluetooth&logoColor=white)](#)
  [![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](#)
  [![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg?style=for-the-badge)](#)
</div>

---

## 🌟 Features

- **Offline Communication**: Reliable messaging without Internet or Cellular Networks.
- **BLE Mesh**: Seamless connections between mobile devices and hardware nodes.
- **LoRa Communication**: Long-range, low-power data transmission over large areas.
- **Multi-hop Routing**: Extend the range through intermediate nodes forwarding packets.
- **Emergency SOS**: Built-in SOS broadcasting for critical situations.
- **Battery-efficient Operation**: Optimized for low-power consumption during extended off-grid periods.
- **Works Without GPS**: Location-independent operation relies purely on mesh topography.

---

## 🚨 Problem Statement

During natural disasters (earthquakes, floods, hurricanes), traditional communication infrastructure such as cellular towers, internet lines, and even GPS satellites can be severely damaged or overloaded. This leaves victims and rescue workers completely disconnected when they need communication the most. 

**MeshWave** solves this critical problem by creating an independent, decentralized, off-grid communication network. It relies on standard smartphones connecting locally to ESP32 nodes via BLE, which then transmit data over vast distances using LoRa technology, hopping from node to node to reach the intended destination.

---

## 🏗️ Architecture

```mermaid
graph LR
    subgraph Mobile
        A[Android App 1]
    end
    
    subgraph Mesh Node 1
        B[ESP32]
        C[LoRa Module]
    end
    
    subgraph Mesh Node 2
        D[LoRa Module]
        E[ESP32]
    end
    
    subgraph Mobile
        F[Android App 2]
    end

    A <-->|BLE| B
    B <-->|SPI| C
    C <-->|Radio Frequency 433MHz| D
    D <-->|SPI| E
    E <-->|BLE| F
```

### 🔄 Workflow

1. **Message Generation**: User sends a text message from the MeshWave Android Application.
2. **Local Transmission**: The app connects to the nearest ESP32 hardware node via Bluetooth Low Energy (BLE).
3. **LoRa Encoding**: The ESP32 prepares the message payload and sends it to the connected LoRa SX1278 module.
4. **Long-Range Broadcast**: The LoRa module broadcasts the packet over radio frequency.
5. **Multi-Hop Routing (if needed)**: Other intermediate ESP32 nodes receive the packet. If they are not the intended destination, they forward (hop) the packet to extend the network's range.
6. **Delivery**: The destination ESP32 node receives the packet, relays it over BLE to the destination Android device, and the message is displayed to the final user.

---

## 🛠️ Technology Stack

### Mobile
- **Language**: Kotlin
- **Framework**: Jetpack Compose, Android SDK
- **Architecture**: MVVM, Clean Architecture

### Embedded
- **Hardware Platform**: ESP32
- **Framework**: Arduino Core / ESP-IDF
- **Language**: C/C++

### Communication
- **Short-Range**: Bluetooth Low Energy (BLE)
- **Long-Range**: LoRa (SX1278 transceiver)
- **Protocol**: Custom Mesh Routing Protocol (TTL, Deduplication, Hop Counts)

### Development Tools
- Android Studio, VS Code, PlatformIO, Gradle

---

## 🔌 Hardware Requirements

To build a single MeshWave node, you need:

- **ESP32 DevKit V1**: Core microcontroller.
- **SX1278 LoRa Module**: Transceiver for long-range RF communication.
- **433 MHz Antenna**: For optimal LoRa transmission.
- **OLED SSD1306 (Optional)**: Display for node status and debugging.
- **Battery**: Li-Po/18650 with a suitable charging circuit for portability.
- **Push Button**: For manual resets or triggers.
- **LED & Buzzer**: For visual and auditory status indicators (e.g., SOS alerts).

---

## 📂 Project Structure

```text
MeshWave/
├── .github/          # GitHub Actions workflows and templates
├── app/              # Android application source code (Kotlin)
├── docs/             # Extensive documentation and design files
├── esp32/            # Embedded firmware for ESP32 nodes (C/C++)
├── fastlane/         # Automation for Android app deployment
├── gradle/           # Gradle build system wrapper
├── tools/            # Utility scripts for development
├── README.md         # Project documentation (You are here)
├── LICENSE.md        # MIT License file
├── CHANGELOG.md      # Release history
└── AGENTS.md         # AI Agent and codebase guidance
```

---

## 🚀 Installation & Setup

### 1. Android Application
1. Clone the repository: `git clone https://github.com/yourusername/MeshWave.git`
2. Open the project in **Android Studio**.
3. Sync Gradle and build the project.
4. Run the app on an Android device (Emulators do not support BLE).
5. Grant the necessary permissions (Location, Nearby Devices/Bluetooth).

### 2. ESP32 Firmware
1. Open the `esp32/` directory in **VS Code** with the **PlatformIO** extension installed (or Arduino IDE).
2. Install necessary libraries (e.g., LoRa, SSD1306) via the library manager.
3. Connect your ESP32 board via USB.
4. Compile and upload the firmware.

### 3. Connecting and Testing
1. Power on at least two ESP32 MeshWave nodes.
2. Open the Android app and navigate to "Connect".
3. Select your local BLE Mesh node.
4. Send a message from App 1 -> Node 1 -> Node 2 -> App 2 to verify successful LoRa communication.

---

## 🌍 Applications

- **Disaster Response**: Connecting victims with rescue teams when cell towers fall.
- **Search and Rescue (SAR)**: Team coordination in deep forests or mountainous terrain.
- **Rural Communication**: Bridging the gap in deeply isolated communities without internet.
- **Military Communication**: Decentralized, off-the-grid tactical messaging.
- **Remote Expeditions**: Reliable comms for hikers, sailors, and explorers.

---

## 🔮 Future Scope

- **Encrypted Messaging**: Implementing Noise Protocol and end-to-end encryption.
- **File Transfer**: Support for small compressed images or coordinate files.
- **Voice Communication**: Low-bitrate digital voice over LoRa.
- **Mesh Optimization**: Dynamic routing, AI-assisted pathfinding, and self-healing topologies.
- **Cross-Platform**: iOS application support.

---

## 🤝 Contributors

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 📄 License

Distributed under the MIT License. See `LICENSE.md` for more information.

---

## 🙏 Acknowledgements

- Built with passion for open-source and emergency readiness.
- Thanks to the developers of the LoRa and BLE libraries for ESP32.
- Inspired by disaster relief workers worldwide.
