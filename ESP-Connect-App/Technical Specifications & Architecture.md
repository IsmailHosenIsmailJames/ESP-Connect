# **ESP Connect: Technical Specifications & Architecture**

This document provides a detailed breakdown of the technical architecture for the **ESP Connect** platform. It covers the core components, communication protocols, and security measures implemented to ensure a robust and scalable solution.

## **1. System Architecture**

The **ESP Connect** platform follows a client-server architecture with three primary components:

* **ESP32 Device (Client):** The edge device responsible for local operations, sensor readings, and executing commands.  
* **Mobile App (Client):** The user interface for configuration, monitoring, and control.  
* **WebSocket Server (Server):** The central hub for authentication, message routing, and data brokering.

### **Communication Flow**

1. **Initial Provisioning (Bluetooth LE):**  
   * The mobile app initiates a BLE scan to discover ESP32 devices advertising as ESP-Connect-XXXX.  
   * The app authenticates the user with the server, receiving a temporary session token.  
   * A secure BLE connection is established. The app sends the Wi-Fi SSID and password to the ESP32, along with a unique **Device ID** and a cryptographically strong, randomly generated **pre-shared key**.  
   * The ESP32 stores the Device ID, pre-shared key, Wi-Fi credentials, and the server URL in its non-volatile memory (NVS).  
2. **Network Communication (WebSocket):**  
   * The ESP32 connects to the specified Wi-Fi network.  
   * It then establishes a WebSocket connection to the server using a TLS/SSL-encrypted (wss://) endpoint.  
   * Authentication is performed by sending the Device ID and the pre-shared key in a handshake or the first message.  
   * The server verifies the credentials and associates the WebSocket session with the authenticated user's account.  
3. **App-to-Device Message Flow:**  
   * The mobile app sends a message to the server, including the target **Device ID**.  
   * The server checks that the app's user account has ownership of the target device.  
   * If authorized, the server routes the message to the corresponding WebSocket session.  
4. **Device-to-Device Message Flow:**  
   * An authenticated ESP32 sends a message to the server, including the target **Device ID** of another ESP32.  
   * The server checks that the sending device and the target device are both registered under the same user account.  
   * If authorized, the server routes the message to the target device.

## **2. Security and Authentication**

Security is a core design principle of the platform.

### **User Authentication**

The mobile app handles user authentication using standard, robust methods (e.g., OAuth, token-based authentication) with the central server. The user's password is **never** stored on or transmitted to the ESP32.

### **Device Authentication**

Each ESP32 is identified by its unique **Device ID** and authenticated using the strong **pre-shared key**. The server is the only entity that knows which Device ID is linked to which user account. This prevents unauthorized devices from connecting and spoofing another device's identity.

### **Data Encryption**

All communication between the app, the ESP32, and the server is encrypted using TLS/SSL. The WebSocket protocol (wss://) ensures end-to-end encryption for all data in transit. The pre-shared key is used for authentication, not for the main data encryption, which is handled by TLS.

## **3. Communication Protocols**

* **Bluetooth Low Energy (BLE):**  
  * **Role:** Used for initial, short-range device provisioning.  
  * **Services:** The ESP32 will advertise a custom BLE service with a unique ID for discovery.  
  * **Characteristics:** It will expose specific characteristics for writing Wi-Fi credentials, the Device ID, and the pre-shared key. The write operations will require a secure, temporary pairing code.  
* **WebSocket (WSS):**  
  * **Role:** The primary, long-range communication protocol for real-time, bidirectional messaging.  
  * **Endpoint:** The server will expose a secure WebSocket endpoint (wss://).  
  * **Message Format:** All messages will be in a standardized JSON format. Each message must contain a type field (e.g., "command", "status") and relevant payload data. For messages routed through the server, they will also contain a target_device_id field.

## **4. Message Protocol Specification**

The JSON message protocol ensures clear and consistent communication.

### **Example Messages**

#### **App to Device Command**

```json
{  
    "type": "command",  
    "target_device_id": "87f3b4d-a1c2-4e5f-8b9d-c0e1f2a3b4c5",  
    "payload": {  
        "action": "turn_on_light",  
        "value": 255  
    }  
}
```
#### **Device to Server Status Update**

```json
{  
    "type": "status",  
    "source_device_id": "87f3b4d-a1c2-4e5f-8b9d-c0e1f2a3b4c5",  
    "payload": {  
        "sensor_reading": 42.5,  
        "battery_level": 85  
    }  
}
```

#### **Device-to-Device Command**

```json
{  
    "type": "command",  
    "source_device_id": "87f3b4d-a1c2-4e5f-8b9d-c0e1f2a3b4c5",  
    "target_device_id": "a9b8c7d-e6f5-g4h3-i2j1-k0l9m8n7o6p5",  
    "payload": {  
        "action": "activate_relay",  
        "delay_ms": 500  
    }  
}
```

## **5. Mobile App (Flutter) Implementation**

The mobile app is being developed using the Flutter framework, which offers a single codebase for building native applications on both iOS and Android.

### **Key Packages and Libraries**

The following core packages will be used to handle the primary communication and state management functionalities:

* **flutter_blue_plus:** This is the primary package for handling Bluetooth Low Energy (BLE) communication. It provides a simple, cross-platform API for scanning for devices, connecting to them, and reading/writing to their characteristics. It will be used exclusively for the initial provisioning step.  
* **web_socket_channel:** This package provides the necessary tools for establishing and managing a secure WebSocket connection (wss://) with the central server. It allows for a stream-based, bidirectional communication, which is ideal for real-time control and status updates.  
* **State Management:** The app will use a modern state management solution like **Riverpod** or **Provider** to ensure a clean, predictable, and scalable architecture. This will separate the app's business logic from its UI, making it easier to manage device states, user authentication, and data streams from the WebSocket server.

### **Architecture and Data Flow**

The app's architecture will be designed to handle the asynchronous nature of IoT communication gracefully:

1. **BLE Provisioning:**  
   * The app's DiscoveryScreen will use flutter_blue_plus to scan for nearby ESP32 devices.  
   * When a device is selected, the app will connect, discover services, and write the Wi-Fi credentials and device-specific keys to the appropriate BLE characteristics.  
   * The app will handle connection state changes and provide a clear user interface for the provisioning process.  
2. **WebSocket Integration:**  
   * Once a device is provisioned, the app's MainController will establish a connection to the WebSocket server using web_socket_channel.  
   * This connection will be maintained throughout the app session.  
   * Incoming messages from the server will be processed by a dedicated service, which will then update the application's state (e.g., a device's status, a sensor reading).  
   * Outgoing messages (user commands) will be formatted as JSON and sent via the WebSocket sink.  
3. **UI/UX:**  
   * The user interface will be built using Flutter's declarative widgets.  
   * It will include a list of connected devices, individual control panels for each device, and a real-time log of communication events.  
   * The UI will reactively update based on the state changes, which are triggered by incoming WebSocket messages.  
   * The app will implement a simple loading state or a splash screen to wait for the user to be authenticated and for the WebSocket connection to be ready.

## **6. Development Phases**

The development of the **ESP Connect** platform will be structured into the following phases to ensure a methodical and efficient process.

### **Phase 1: Research and Planning**

* **Architectural Design:** Finalize the system architecture, including the roles of the ESP32, server, and mobile app.  
* **Technology Stack:** Confirm the technology choices for each component (ESP32 with ESP-IDF, Flutter, server-side technology like Node.js or Python).  
* **Protocol Specification:** Fully define the JSON message protocol for all communication types (app-to-device, device-to-app, device-to-device).

### **Phase 2: Core Infrastructure Development**

* **WebSocket Server:** Build a secure WebSocket server with endpoints for authentication and message routing. Implement the logic to manage user accounts, map Device IDs to user sessions, and route messages securely.  
* **ESP32 Firmware (Core):** Develop the foundational ESP32 firmware. This includes implementing the BLE provisioning logic to accept Wi-Fi and security keys, and the WebSocket client logic to connect to the server and handle incoming/outgoing messages.

### **Phase 3: Mobile App Development**

* **UI/UX Design:** Create the user interface for the mobile app, focusing on a clean and intuitive design for device discovery, control, and monitoring.  
* **Authentication Flow:** Implement the user authentication process within the app to securely log in and obtain a session token.  
* **BLE Provisioning Logic:** Build the front-end logic for the BLE discovery and provisioning process, using the flutter_blue_plus package.  
* **Real-time Communication:** Integrate the WebSocket client (web_socket_channel) to maintain a persistent connection for real-time control and data updates.

### **Phase 4: Integration and Testing**

* **End-to-End Testing:** Conduct comprehensive testing to ensure all components work together seamlessly. This involves testing the full loop: BLE provisioning, WebSocket connection, app-to-device commands, and device-to-device communication.  
* **Security Audits:** Perform a security review to identify and address any potential vulnerabilities in the authentication and data encryption processes.  
* **Performance Optimization:** Optimize the firmware and app to ensure low latency and efficient resource usage on the ESP32 and mobile device.

### **Phase 5: Deployment and Maintenance**

* **Server Deployment:** Deploy the WebSocket server to a scalable cloud platform.  
* **App Release:** Publish the Flutter app to the Apple App Store and Google Play Store.  
* **Documentation and Support:** Finalize all documentation and establish a support channel for users.  
* **Feature Roadmap:** Plan and prioritize future enhancements and new features for subsequent releases.
