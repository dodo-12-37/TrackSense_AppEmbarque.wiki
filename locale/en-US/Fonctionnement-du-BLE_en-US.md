# Bluetooth

## Operation of Bluetooth Low Energy (BLE) (source: ChatGPT)

The operation of Bluetooth BLE is based on a client-server architecture. There are two main roles in this architecture:

- Central hardware (Central): It acts as the client and is responsible for initiating and controlling connections with BLE peripheral hardware. The central hardware is typically a smartphone, tablet, or computer.

- Peripheral hardware (Peripheral): It acts as the server and provides services and characteristics that can be used by the central hardware. Peripheral hardware can be sensors, smartwatches, fitness trackers, thermometers, etc.

The communication process between central hardware and BLE peripheral hardware includes the following steps:

1. Discovery: The central hardware starts by scanning the surroundings for nearby BLE hardware. When it detects peripheral hardware, it retrieves information such as its name, unique identifier (MAC address), and the services it offers.

2. Connection: Once the central hardware has identified the peripheral hardware it wants to communicate with, it establishes a connection with it. This connection is typically initiated by the central hardware.

3. Services and Characteristics: Once the connection is established, the central hardware explores the services and characteristics offered by the peripheral hardware. Services are sets of logical functionalities, while characteristics are specific data units that can be read, written, or notified.

4. Data Exchange: The central hardware can interact with the characteristics of the peripheral hardware by reading or writing data. This data can represent sensor readings, commands to execute, status information, and more.

5. Client-Server Interaction: The central device can act as a client, requesting data from the peripheral device (e.g., reading a heart rate value) or configuring the device (e.g., setting notification preferences). The peripheral device acts as a server, responding to these requests.

6. Data Transmission Modes:

   - Notification: The peripheral device can send data updates to the central device without the latter explicitly requesting them. This is useful for real-time data such as sensor readings.
   - Indication: Similar to notifications, but the peripheral device expects an acknowledgment from the central device after sending an update.
   - Read/Write: The central device can read data from characteristics or write data as needed.

7. Disconnection: When communication between central and peripheral hardware is no longer needed, the central hardware can disconnect from the peripheral hardware.

## Server Architecture on an ESP32

![Principle](./Images/GATT_BLE.jpeg)

[Image Source](https://randomnerdtutorials.com/esp32-bluetooth-low-energy-ble-arduino-ide/)

A BLE server on an ESP is composed as shown in the image above.
- The profile is the set of services offered by the ESP.
- A service is generally related to a sensor (e.g., BME280). Each service must have a unique identifier.
- Characteristics are related to each value provided by the sensor (e.g., temperature, pressure, humidity). Each characteristic must have a unique identifier.
- Each characteristic consists of properties, a value, and a description:
    - Properties can be: read (the client can read the value), write (the client can modify the value), and notify (the server sends the value).
    - The value is of type `String` for writing and `std::string` for reading (on the ESP). The maximum size of the characteristic value is 512 bytes (or 512 characters).
    - The description must have a unique identifier. It is a `String` that will be displayed to describe the value.

The ESP will advertise its Profile to be visible to clients. When a client is connected, it stops advertising.

## Assigned Numbers

There are standards used for UUIDs for appearance, services, characteristics, and descriptors. All assigned numbers are available [on the official website](https://www.bluetooth.com/specifications/assigned-numbers/).

For example, the battery level of peripheral hardware is recognized everywhere; you need to define the following UUIDs:
- Service: `0x180F`
- Characteristic: `0x2A19`
- Descriptor: `0x2901`

For example, to define the server as a mouse, you need to define the appearance with UUID `0x03C2`.

## Useful References:
- [Raspberryme: ESP32 BLE (Bluetooth Low Energy) Server and Client](https://www.raspberryme.com/serveur-et-client-esp32-ble-bluetooth-low-energy/)
