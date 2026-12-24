# Nicola De Cinque

MSc student in Computer and Automation Engineering at Università Politecnica delle Marche (Ancona, Italy).

I work on software development, AI and cybersecurity, with a focus on the security of systems built around LLMs. I also enjoy projects close to hardware: microcontrollers, sensors and small robots.

For my bachelor's thesis, written during a cybersecurity internship at UNIVPM, I built a hardware-in-the-loop prototype where an LLM agent controls a physical lock through tool calling. I red-teamed it with 20 prompt injection attacks, comparing a cloud model and a local one, and designed a layered defense based on NeMo Guardrails and deterministic checks on tool calls.

## Projects

- [Galvatore](https://github.com/decinquenicola/galvatore): personal project that continues my bachelor's thesis, at an early stage. A security layer for LLM agents that control physical hardware: a Rust proxy on the PC will check every tool call against explicit rules, and the STM32 firmware will refuse unsafe commands on its own, even if the PC is compromised.
- [eth-adam](https://github.com/BlockchainzGurus/eth-adam): team project for the Software Security & Blockchain course, in progress. The system analyzes a GitHub repository (SBOM, SAST, DAST, LLM review) and records a certificate of the result on a private Hyperledger Besu blockchain.
- [MORPHEUS](https://github.com/decinquenicola/MORPHEUS): route planner for astronaut walks on Mars, built at the NASA Space Apps Challenge 2026. Uses NASA orbital data of Jezero crater and OR-Tools to choose where to go within oxygen, slope and radiation limits.
- [DriveAPP](https://github.com/decinquenicola/DriveAPPKotlin): app for driving school students, written twice, in Kotlin ([Android](https://github.com/decinquenicola/DriveAPPKotlin)) and Flutter ([cross-platform](https://github.com/decinquenicola/DriveAPPDart)).
- [BFMC27_Parking](https://github.com/decinquenicola/BFMC27_Parking): course project developed to support the UNIVPM team in the Bosch Future Mobility Challenge. Autonomous parallel parking for their 1:10 scale car (ROS 2, Jetson Orin Nano, LiDAR, bird's-eye camera): slot detection on an occupancy grid, maneuver planning and execution on the real car.
- [STM32_VL53L1X](https://github.com/decinquenicola/STM32_VL53L1X): C library to run several VL53L1X distance sensors on one I2C bus with STM32 boards.
- [discoSTM](https://github.com/decinquenicola/discoSTM): music visualizer. A Python script analyzes the PC audio and an STM32 drives LEDs and an OLED display in real time.

## Games and simulators

- [Shipler](https://github.com/decinquenicola/shipler): first-person elevator simulator built with Godot. The electrical system and the mechanics are simulated: wires, contacts, ropes and safety devices can be measured with a multimeter, tampered with and repaired, and the lift behaves accordingly. Two levels, one of them a 50-storey skyscraper. In Italian, with a Windows build in the releases.
- [arcaDeMX](https://github.com/decinquenicola/arcaDeMX): 3D stage lighting simulator built with Godot. You rig moving heads, washes, strobes and lasers on the stage, design wave effects and time them to music on a cue timeline, with simulated DMX universes and realistic motor movement. In English and Italian, with a Windows build in the releases.

## Tools I use

- **AI and security:** LLM agents with Gemini and Mistral APIs (tool calling, context handling), Ollama, NeMo Guardrails, AI red teaming, threat modeling (STRIDE, CAPEC), Kali Linux, Wireshark
- **Software:** Python, Kotlin, Dart and Flutter, C#, Qt, MySQL, Android Studio, Git
- **Embedded and robotics:** C and C++, STM32 (HAL, CubeIDE), Arduino, ROS 2
- **Games and 3D:** Godot (GDScript), Unity, Blender with Python scripting
- **Other:** MATLAB

Outside of code I like photography, video editing and live audiovisual shows.

## Contact

[LinkedIn](https://www.linkedin.com/in/decinquenicola) · nicola.decinque@outlook.it
