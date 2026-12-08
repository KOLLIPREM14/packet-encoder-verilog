# Packet Encoder (Verilog)

An FSM-based packet encoder written in Verilog. It takes a destination address, a payload size and a stream of payload bytes, and outputs a framed packet: **header (address + size) → payload → parity byte**. Simulated and verified in Vivado.

## Packet Format

| Order | Field   | Width  | Description                                           |
|-------|---------|--------|-------------------------------------------------------|
| 1     | Address | 8 bits | Destination address                                   |
| 2     | Size    | 8 bits | Number of payload bytes                               |
| 3     | Payload | N bytes| Data bytes (N = size)                                 |
| 4     | Parity  | 8 bits | Bit 0 holds the XOR parity of all bits in addr, size and payload |

## FSM States

| State         | Description                                                     |
|---------------|-----------------------------------------------------------------|
| `idle`        | Waits for `ip_valid`; latches address and size                  |
| `header_addr` | Outputs the destination address                                 |
| `header_size` | Outputs the payload size (goes straight to parity if size = 0)  |
| `payload`     | Passes payload bytes through while `ip_valid` is high           |
| `parity`      | Outputs the parity byte, then returns to `idle`                 |

## Ports

| Port               | Dir    | Width | Description                         |
|--------------------|--------|-------|-------------------------------------|
| `clk`              | Input  | 1     | Clock                               |
| `reset_n`          | Input  | 1     | Active-low asynchronous reset       |
| `ip_valid`         | Input  | 1     | Input data valid / start of packet  |
| `destination_addr` | Input  | 8     | Destination address                 |
| `payload_size`     | Input  | 8     | Number of payload bytes             |
| `payload_data_in`  | Input  | 8     | Payload byte input                  |
| `packet_out`       | Output | 8     | Encoded packet output               |
| `packet_valid`     | Output | 1     | High when `packet_out` is valid     |

## Files

- `packet_encoder.v` – Design (RTL)
- `packet_encoder_tb.v` – Testbench
- `Packet_Encoder_waveforms.png` – Simulation waveform

## Simulation

The testbench sends one packet:

| Input            | Value        |
|------------------|--------------|
| Address          | `0xAA`       |
| Size             | `0x03`       |
| Payload          | `11 22 33`   |

Expected output sequence on `packet_out`:

```
AA → 03 → 11 → 22 → 33 → 00 (parity)
```

The parity is `00` because the total number of 1s across all bytes is even.

![Simulation waveform](Packet_Encoder_waveforms.png)

## How to Run

1. Open Vivado and create a new project.
2. Add `packet_encoder.v` as a design source and `packet_encoder_tb.v` as a simulation source.
3. Run **Behavioral Simulation** and view the waveform.

## Tools

- Verilog HDL
- Xilinx Vivado

## Author
**KOLLI PREM**
[KOLLIPREM14](https://github.com/KOLLIPREM14)
