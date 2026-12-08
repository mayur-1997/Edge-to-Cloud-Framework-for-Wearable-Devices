# Edge-to-Cloud Framework for Wearable Devices

An end-to-end data pipeline for wearable sensors: **ESP32-C3 firmware** buffers short data clips and streams them over **Bluetooth Low Energy (BLE)** to an **iOS app**, which reassembles them and uploads them to **private, per-user AWS S3 storage** behind **Cognito sign-in**. The firmware keeps recording while the phone is away and re-sends unsent clips when it reconnects, so no data is lost during short disconnections.

> **Status: working prototype.** The firmware currently generates *simulated* sample data in place of a microphone, to test the BLE transport, buffering and cloud upload end to end. Real I2S microphone capture is the next step (see [Roadmap](#roadmap)).

---

## Architecture

```mermaid
flowchart LR
    subgraph Edge["ESP32-C3 (one or more devices)"]
        A[Sample capture<br/>simulated, I2S-ready] --> B[Circular buffer<br/>3 clips, sent flags]
        B --> C[BLE GATT server<br/>notify, 512-byte chunks]
    end
    subgraph Phone["iOS app (Flutter)"]
        D[Multi-device BLE manager] --> E[Protocol parser<br/>header, chunks, end marker]
        E --> F[WAV file in temp storage]
    end
    subgraph Cloud["AWS (Amplify)"]
        G[Cognito User Pool<br/>email sign-in] --> H[Cognito Identity Pool<br/>temporary credentials]
        H --> I[S3 bucket<br/>private/&lbrace;user-id&rbrace;/]
    end
    C -- BLE --> D
    F -- upload --> I
```

| Layer | What it does |
|---|---|
| **ESP32-C3 firmware** (`ESP32C3/`) | Records clips into a 3-slot circular buffer, tracks a `sent` flag per clip, and sends unsent clips over a custom BLE GATT service whenever a phone is connected. Re-advertises automatically after a disconnect. |
| **iOS app** (`app/`) | Flutter app that scans for and connects to multiple ESP32 devices, keeps a buffer per device, validates each clip's markers, writes a WAV file and uploads it to S3. Includes sign-up, email verification and sign-in screens. |
| **AWS backend** (`amplify/`) | Amplify project defining a Cognito User Pool (email sign-in), a Cognito Identity Pool (temporary credentials) and an S3 bucket with per-user private paths. |

---

## BLE transfer protocol

Each clip is sent as one header, a series of data chunks and an end marker, all as GATT notifications on one characteristic.

| Packet | Size | Layout |
|---|---|---|
| Header | 16 bytes | `0xFF 0xAA` start marker · clip index (1 B) · reserved (1 B) · clip size (4 B, little-endian) · timestamp in ms (4 B) · unused (4 B) |
| Data | up to 512 bytes | raw clip bytes, sent in order |
| End marker | 4 bytes | `0xFF 0xBB 0x00 0x00` |

| Setting | Value |
|---|---|
| GATT service UUID | `4fafc201-1fb5-459e-8fcc-c5c9c331914b` |
| Characteristic UUID | `beb5483e-36e1-4688-b7f5-ea07361b26a8` (read, write, notify) |
| Device name | `ESP32_Audio_01` (change per device: `_02`, `_03`, ...) |
| Clip size | 16,000 bytes |
| Buffer | 3 clips (48 KB) |
| Chunk size | 512 bytes, 50 ms between notifications |

### Buffering during disconnection

1. The firmware keeps recording into the circular buffer whether or not a phone is connected.
2. Each finished clip is marked `sent = false`.
3. While connected, the firmware checks for unsent clips every 2 seconds and sends them in buffer order.
4. After a clip's end marker is sent, it is marked `sent = true`.
5. If the phone is away for longer than the buffer holds, the oldest unsent clips are overwritten.

---

## Repository structure

```
ESP32C3/sketch_nov4a/sketch_nov4a.ino   ESP32-C3 firmware (Arduino)
app/                                    iOS app (Flutter), linked as a submodule
amplify/                                AWS Amplify backend (Cognito + S3)
ios/                                    iOS platform files from the original app build
```

Clone with the app included:

```bash
git clone --recurse-submodules https://github.com/mayur-1997/Edge-to-Cloud-AI-Framework-for-Wearable-Devices.git
```

---

## Getting started

### Requirements

- ESP32-C3 board (any ESP32 with BLE works with small changes)
- Arduino IDE or PlatformIO with the ESP32 board package
- Flutter 3.x, Xcode and an iPhone (BLE does not work in the iOS simulator)
- An AWS account and the Amplify CLI

### 1. Firmware

1. Open `ESP32C3/sketch_nov4a/sketch_nov4a.ino` in the Arduino IDE.
2. Select your ESP32-C3 board and port.
3. For more than one device, change the name in `BLEDevice::init("ESP32_Audio_01")`.
4. Upload, and open the Serial Monitor at 115200 baud to watch clips being recorded and sent.

### 2. AWS backend

The real AWS configuration (`amplifyconfiguration.dart`) is **not** in this repo. Create your own:

```bash
cd app
amplify init          # or: amplify pull, to reuse an existing backend
amplify add auth      # Cognito, email sign-in
amplify add storage   # S3, access for authenticated users only
amplify push          # creates the resources and writes lib/amplifyconfiguration.dart
```

Uploads go to `private/{cognito-identity-id}/` in the bucket, so each user can only read and write their own files. Turn on server-side encryption for the bucket in the S3 console.

### 3. iOS app

```bash
cd app
flutter pub get
flutter run           # with an iPhone connected
```

Sign up with your email, enter the verification code, then scan for and connect to your ESP32 devices.

---

## Roadmap

- Replace the simulated samples with real I2S microphone capture (e.g., INMP441) at 16 kHz.
- Measure end-to-end latency, throughput and upload reliability with several devices.
- Use BLE 5 features (larger MTU, 2M PHY) to raise throughput.
- Run on-device inference on the ESP32 and send results along with the raw clips.

---

## Contributors

- **Mayur Sanap** ([GitHub](https://github.com/mayur-1997) · [LinkedIn](https://www.linkedin.com/in/mayur-sanap/)): ESP32-C3 firmware, BLE transfer protocol and buffering, AWS Amplify backend, system integration
- **Nisarg Doshi** ([GitHub](https://github.com/Nisarg20) · [LinkedIn](https://www.linkedin.com/in/ndoshi2/)): iOS app design. The app is developed in [Nisarg20/BLE-integrated-Flutter-iOS-app](https://github.com/Nisarg20/BLE-integrated-Flutter-iOS-app).
