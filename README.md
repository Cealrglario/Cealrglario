## Hi, I'm Carl

I'm a software engineering student at the University of Calgary, mostly interested in embedded systems and firmware. In May 2027 I'm starting an internship at Hexagon as a software verification intern in the Aerospace and Defense department, working on firmware for GNSS systems!

Most of my embedded work so far has come through the Embedded in Embedded (EiE) program at UofC, where I've worked on bare-metal ARM Cortex-M boards and, this past year, the Nordic nRF52840 with Zephyr RTOS.

### What I'm working on

**PC hardware monitor over BLE** ([embedded_in_embedded_2026](https://github.com/Cealrglario/embedded_in_embedded_2026))

This is my final project for my second year of EiE, and now my favourite personal project. An nRF52840 acts as a small "sidecar" display for my PC: a Python script on the PC collects CPU/GPU/RAM usage, clocks, temperatures, power draw and network activity, then sends them over Bluetooth Low Energy to the board, which shows them on an LCD.

- The board runs a custom GATT server on Zephyr, with an LVGL interface and a state machine handling the menus and buttons.
- The PC side uses `bleak` for the BLE client. CPU sensor data comes from reading HWiNFO64's shared memory directly, and GPU data comes from NVML.
- Recently I've been focusing on reliability: the board now re-advertises and clears old data when the connection drops, and I adjusted the BLE buffer sizes so longer strings don't get truncated.

Next I'm planning to add media controls (play/pause, skip, volume) so it can control the PC as well as display info.

### Other projects

- [embedded_in_embedded_2025](https://github.com/Cealrglario/embedded_in_embedded_2025): bare-metal C on an ARM Cortex-M board (interrupts, peripheral drivers, state machines)
- [DisasterReliefProject_OOP_Demo](https://github.com/Cealrglario/DisasterReliefProject_OOP_Demo): a Java project focused on object-oriented design and test-driven development
- [SENG533-Project](https://github.com/Cealrglario/SENG533-Project): Performance evaluation final group project for SENG 533

### Key Skills

- **Languages:** C, C++, Python, Java
- **Embedded:** Zephyr RTOS, nRF52840, STM32, ARM Cortex-M, BLE, I2C, LVGL
- **Other:** POSIX threads, socket programming, Git, OOP, TDD

### Contact

[LinkedIn](https://www.linkedin.com/in/cealrglario/) · elgariocarl05@gmail.com
