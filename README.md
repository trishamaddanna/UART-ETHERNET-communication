# FPGA-Based Multi-Channel Communication System

**Description:** FPGA-based bidirectional communication subsystem integrating a MicroBlaze-based 1G Ethernet interface with 32-channel UART-over-LVDS transmit and receive networks for communication with distributed controller nodes.

---

Developed and synthesized using **Xilinx Vivado**, the architecture establishes a bidirectional data gateway between a **MicroBlaze-based 1G Ethernet infrastructure** and custom **32-channel UART-over-LVDS transmit and receive interfaces**.

The Artix-7-based controller provides **32 transmit and 32 receive channels**, distributed across eight physical connectors, each carrying four TX and four RX channel connections. These interfaces communicate with distributed Virtex-7-based controller nodes. The subsystem supports command distribution, configurable operating modes, peripheral control, and telemetry collection.

---

## 🛠️ Toolchain Infrastructure & Verification Environment

The development and validation process used the following EDA and software tools:

* **FPGA Synthesis & Block Design:** Developed using **Xilinx Vivado System Edition** targeting Artix-7 and Virtex-7 FPGA platforms. The design combines custom VHDL modules with Xilinx IP Integrator components interconnected through an AXI4-based infrastructure.
* **Embedded Software Development:** Programmed within the **Xilinx Software Development Kit (XSDK)** to compile C-based standalone Ethernet applications and network bridge management software executing on the MicroBlaze soft processor core.
* **Graphical User Interface (GUI) App:** Developed using **Qt Creator (C++ / Qt5)** to design an asynchronous multithreaded system monitoring dashboard. The GUI features a dedicated worker thread (`receive.cpp`) managing UDP sockets to prevent interface freezes during high-volume telemetry processing.
* **Hardware Debugging and Validation:** Used **Xilinx Vivado Hardware Manager and Integrated Logic Analyzer (ILA)** to capture and analyze internal FPGA signals, AXI bus handshakes, communication transactions, and telemetry during hardware validation.

---

## 📐 System Architecture & Hardware Components

The system operates as a bidirectional Ethernet-to-UART communication bridge, with command transmission and telemetry reception handled by dedicated hardware and software subsystems.

### 1. MicroBlaze Ethernet Subsystem Components

The Ethernet communications hub is constructed by interfacing dedicated soft IP components with external memory modules over the system crossbar fabric:

* **Xilinx AXI 1G Ethernet Core:** Provides the Ethernet interface through RGMII and transfers received network frames to the MicroBlaze-based embedded system for UDP packet processing.
* **AXI DMA Engine:** Transfers data between AXI streaming interfaces and DDR3 memory using Simple Transfer mode.
* **MicroBlaze Soft Core Processor:** Executes the embedded lwIP network stack, processes incoming GUI commands, and manages communication between the Ethernet subsystem and FPGA-based UART interfaces.

### 2. Data Synchronizer Components (`AXI_To_Tx_Bridge.vhd`)

Implements the downward command-processing interface, transferring decoded command data from the AXI-Stream interface to the transmit-channel logic.

* **AXI-Stream Interface:** Receives and captures 32-bit streaming data words from the processor-side AXI data path.
* **Protocol Parsing FSM:** Implements an FSM to capture AXI-Stream data, identify packet boundaries, validate packet framing, decode control information, and extract command payloads. It also monitors m_axis_tlast to handle stream termination.
* **Array Payload Demultiplexer:** Distributes decoded command data into parallel channel structures (`data_array`) for subsequent processing by the transmit modules.

### 3. VHDL UART Components over LVDS

Implements 32 parallel UART transmit channels and 32 parallel UART receive channels over LVDS physical interfaces, enabling simultaneous communication with distributed controller nodes.

**Physical Interface:** The controller exposes eight physical connectors, each carrying four TX and four RX channel connections.

* **32-Channel Transmit Network (`Tx_Channel.vhd`):** Implements 32 parallel UART transmit channels operating with a 10 MHz TX clock and a 10 Mbps UART bit rate. Supports multiple configurable packet structures. A mode-selection signal selects the appropriate packet for transmission.
* **32-Channel Receive Network (`Rx_GC_To_ABCU.vhd`):** Implements 32 parallel UART receive channels using a 200 MHz sampling clock to receive 10 Mbps serial data. Each UART bit period is sampled 20 times. The receiver evaluates the central samples (samples 5–15, inclusive) using majority voting to determine the received logic level, improving noise tolerance during LVDS communication.

### 4. Upward Telemetry Bridge Components (`Rx_To_Axi_Bridge.vhd`)

Coordinates the real-time aggregation and uplink packaging of return status variables:

* **Input Strobe Synchronization Logic:** Detects valid-data transitions using synchronized receiver-valid signals to trigger synchronous telemetry capture.
* **Hardware Snapshot Register Banks:** Capture temperature measurements from the SPI-driven temperature sensor block, together with system-status signals.
* **AXI-Stream Master Assembler:** Organizes the captured telemetry and status registers into a 7-word AXI-Stream data frame and asserts m_axis_tvalid to transfer the data to the Ethernet subsystem.

---

## ⚡ Bidirectional Communication Flow Mechanics

Information streams through the communication core over two independent, concurrent processing pipelines.

### 1. Downward Control Path (GUI ➔ Ethernet ➔ UART ➔ Controller Nodes)

1. **GUI Command Generation:** The operator configures system parameters through the Qt dashboard. The GUI packs these variables into a data payload and transmits it over UDP.
2. **Ethernet Reception:** The Xilinx Ethernet block receives the packet and passes it to the MicroBlaze processor, which acts as the Ethernet-to-UART bridge.
3. **Bridge Decoding:** The downward hardware bridge receives data over an AXI-Stream interface. Its protocol parsing FSM identifies packet boundaries, validates packet framing, extracts control information, and distributes decoded parameters into parallel channel structures (`data_array`).
4. **Multi-Mode Packet Transmission:** Upon receiving an external synchronization trigger, the transmit channels capture the required register values and serialize command packets according to the selected operating mode.
5. **Packet Timing:** Implements a hardware-controlled 50 µs interval between applicable packet transmissions to maintain communication timing requirements.

### 2. Upward Telemetry Path (Controller Nodes ➔ UART ➔ Ethernet ➔ GUI)

1. **Packet Reception and Classification:** Incoming serial data from the distributed controller nodes is captured by the 200 MHz receiver logic. Received packet headers are decoded to identify packet types based on their function identifiers.
2. **CRC Validation:** CRC-8 validation is performed on received packets before accepting the corresponding data.
3. **Telemetry Bridging:** The upward bridge block aggregates valid receiver signals, snapshots real-time telemetry and status parameters, and generates a 7-word burst stream.
4. **Ethernet Upload:** The AXI DMA engine triggers a simple transfer, moving the telemetry burst into memory. The embedded server encapsulates the telemetry data into a structured UDP packet and transmits it back to the host PC to update the monitoring dashboard in real time.

---

## 💻 Integrated Applications & Firmware Stack

The operational stack maps across three separate firmware and software application layers.

### 1. Bootloader Application (`bootloader.c`)

Resides in primary non-volatile Quad-SPI (QSPI) Flash memory. Upon a power-on-reset (POR) or hardware reset condition, it initializes the QSPI Flash interface, locates the SREC image in flash memory, copies the binary application sections into DDR3 RAM, and transfers execution to the loaded application.

### 2. Ethernet Application (`echo.c` / `main.c`)

An embedded standalone application executing on the MicroBlaze processor core using the **lwIP (Lightweight IP) protocol stack**. It establishes network interface bindings, initializes UDP protocol control blocks, and continuously polls `xemacif_input()` to process incoming Ethernet frames. The application invokes `transfer_data()` to manage the associated DMA data transfers.

### 3. Qt Graphical User Interface Dashboard

A cross-platform desktop monitoring application designed in C++ utilizing Qt5 frameworks.

* **Main Interface Thread:** Manages the graphical panels, maps parameter choices to hexadecimal data representations, and performs the required parameter calculations.
* **Worker Thread Interface:** Implements an asynchronous worker block (`receive.cpp`) moved onto an independent `QThread`. This thread processes low-level socket connections, intercepts incoming packets, extracts telemetry datagrams using `Datagram.left(29)`, and forwards the resulting data to the GUI thread.

---

## 📂 Repository Layout & Project Artifacts

This repository catalogs architectural verification diagrams, timing waveforms, embedded codebases, and script assets used to validate the system.

### 💻 Hardware Design & Simulation Codebases

* `ABCU.vhd` — Top-level synthesizable structural block integrating the 32-channel TX and RX communication networks with the Ethernet and external LVDS interfaces.
* `ABCU_Package.vhd` — Shared VHDL package defining custom data types and array structures.
* `AXI_To_Tx_Bridge.vhd` — Downward AXI-Stream command parser implementing header decoding, frame validation, and payload distribution.
* `Tx_Channel.vhd` — 32-channel UART transmit logic operating with a 10 MHz TX clock, supporting configurable packet formats, CRC-8 frame processing, and hardware-controlled packet timing.
* `Rx_GC_To_ABCU.vhd` — 32-channel UART receive logic operating with a 200 MHz sampling clock, incorporating input synchronization, oversampling, majority voting, and CRC-8 validation.
* `Rx_To_AXI_Bridge.vhd` — Upward bridge manager bundling telemetry snapshot frames into AXI-Stream bursts.
* `Temp_sensor.vhd` — Synthesizable SPI controller reading digital temperature measurements from an external temperature sensor over a 1 MHz SPI clock.
* `coverage_pulse_gen.vhd` — VHDL timing core generating synchronized control envelopes around configurable pulse events.

### 🔌 Embedded C Firmware & Software Applications

* `bootloader.c` — SREC bootloader firmware running on MicroBlaze to initialize QSPI flash memory configurations and load application images into memory.
* `echo.c` / `main.c` — Standalone lwIP embedded C application handling network bindings, UDP protocol control blocks, and AXI DMA Simple Transfer operations.

### 🖥️ Graphical User Interface (GUI) App Codebases

* `main.cpp` — Qt application entry point responsible for initializing the application and launching the main window.
* `mainwindow.cpp` / `mainwindow.h` — Qt dashboard layout handling parameter conversions, configuration controls, and memory binary uploads.
* `receive.cpp` / `receive.h` — Asynchronous worker-thread implementation handling UDP socket reception and extraction of telemetry data for delivery to the GUI.

### 🗺️ System Layout Block Blueprints

* `abcu_block_diagram.png` — Block diagram illustrating the unified system architecture across data synchronizers, 32-channel TX/RX paths, and AXI telemetry interfaces.
* `ethernet_uart_bridge.png` — Detailed hardware block diagram exported from Vivado tracking MicroBlaze connections, AXI interconnect lines, peripheral cores, and channel interfaces.

### 🖥️ Qt User Interface Dashboard Captures

* `gui_calibration.png` — Dashboard view illustrating configurable operating modes and real-time hexadecimal transmission and reception monitoring.
* `gui_normal.png` — Dashboard view illustrating parameter configuration and telemetry monitoring.
* `gui_array_geometry.png` — Interface representation displaying a configurable 16x8 matrix layout.
* `gui_group_controller_unit.png` — Interface screenshot displaying status indicators for multiple independent communication channels.
* `gui_gc1_dialog_box.png` — Modular pop-up panel detailing binary ON/OFF control selections and status diagnostics.
* `gui_rfif_cal_unit.png` — Monitoring panel displaying voltage profiles, temperature status, and diagnostic indicators.

### 📜 Protocol Frame Structures & Message Formats

* `otrm_power_pkt.png` — Structural byte map illustrating a configurable control packet layout and associated control-bit allocations.
* `dwell_phase_pkt.png` — Architectural reference layout defining a parameter message format and its data-field organization.
* `calibration_pkt.png` — Architectural reference layout defining a configuration message format and its parameter-field organization.

### 📊 Real-Time Hardware Logic Waveforms

* `txrx_waveform_calibpkt.png` — Single-channel handshake timing trace verifying transaction-level byte execution and physical serial interface signals.
* `txrx_waveform_normalphasepkt.png` — Single-channel handshake timing trace verifying serial communication transactions and synchronization signals.
* `txrx_waveform_otrmpowerpkt.png` — Serial timing trace tracking packet reception and header-matching operations.
* `txmultichan_waveform_calibpkt.png` — Multi-channel simulation waveform demonstrating simultaneous parallel bus data output across multiple channels.
* `txmultichan_waveform_normalphasepkt.png` — Multi-channel simulation waveform demonstrating simultaneous parallel bus data output under a configurable operating mode.
* `README.md` — Main technical documentation page.
