# Hack-n-Hook Controller

The Hack-n-Hook controller is a 3D-printed fishing rod that lets players control the game by casting the rod and turning the reel crank. This repository contains the rod’s 3D models and ESP32 firmware. The game has its own [Hack-n-Hook repository](https://github.com/ManuYT-dev/Hack-n-Hook).

## Hardware

- The **Heltec WiFi Kit 32 V3** sits at the base of the rod and runs the controller’s C++ firmware. It processes signals from the rotary encoder and motion sensor to determine reel direction and casting speed. It also reads the crank button. The board sends each of these inputs to the game as a three-byte notification over Bluetooth Low Energy (BLE).
  <img width="601" height="312" alt="HTIT-WB32_V3" src="https://github.com/user-attachments/assets/efaa3d1f-affe-4321-8485-6cc7119e08d2" />


- **GIAK KY-040 Rotary Encoder** — Serves as the reel crank and measures its rotation.
  <img width="522" height="522" alt="image" src="https://github.com/user-attachments/assets/b5ca0623-de76-4a7d-88a8-ed5a89ac6c05" />

- **APKLVSR GY-521 MPU6050 motion sensor** — Uses its accelerometer and gyroscope to detect casting motions.
  <img width="522" height="522" alt="image" src="https://github.com/user-attachments/assets/b3ad0d5c-d86f-4e2d-bab2-717e846a99e0" />


## Repository Structure

| Directory                                | Contents                          |
| ---------------------------------------- | --------------------------------- |
| [`3D_Modelle_Rute/`](./3D_Modelle_Rute/) | 3D models for the fishing rod     |
| [`ESP32_Code/`](./ESP32_Code/)           | Firmware for the ESP32 controller |

## Assembled Controller

<img width="3072" height="4096" alt="IMG-20261128-WA0054" src="https://github.com/user-attachments/assets/7589f6e7-58da-4443-8e8e-05530671e962" />
<img width="3072" height="4096" alt="IMG-20261128-WA0066" src="https://github.com/user-attachments/assets/129cad84-2314-4260-9e90-8027fd451967" />
<img width="3072" height="4096" alt="IMG-20261128-WA0064" src="https://github.com/user-attachments/assets/226bfdca-0212-4030-bfb5-fec8961f2bbb" />

- [@potexxi](https://github.com/potexxi)
- [@K-Debbabi](https://github.com/K-Debbabi)
- [@ManuYT-dev](https://github.com/ManuYT-dev)
- [@ITzZysn](https://github.com/ITzZysn)
- [@csharp-maxxer](https://github.com/csharp-maxxer)
