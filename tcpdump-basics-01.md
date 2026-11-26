# Tcpdump – Basic Commands

## Introduction

`tcpdump` is a powerful command-line packet analyzer used to capture and inspect network traffic. It allows you to monitor packets transmitted and received over network interfaces and save captured traffic for further analysis.

## 1. Display Help

```bash
tcpdump -h
```

**Description:**

Displays the help information, including available options and command-line arguments.

Use this command to explore the available features and options of tcpdump.

## 2. List Network Interfaces

```bash
tcpdump -D
```

**Description:**

Lists all available network interfaces that tcpdump can capture traffic from.

**Example Output:**

```text
1.en0
2.lo0
3.eth0
4.any
```

*Note: Available interfaces depend on your operating system.*

## 3. Capture Packets on a Specific Interface

```bash
tcpdump -i en0 --print
```

**Description:**

Captures and displays network packets on the `en0` network interface in the terminal.

- `-i`: Specifies the network interface.
- `en0`: The name of the network interface.
- `--print`: Prints captured packets to the terminal (this is the default behavior).

Press `Ctrl + C` to stop packet capture.

## 4. Capture and Save Packets to a File

```bash
tcpdump -i en0 -w en0packet.pcap
```

**Description:**

Captures network traffic on the `en0` interface and saves the captured packets to a file named `en0packet.pcap`.

- `-i en0`: Specifies the network interface.
- `-w`: Writes captured packets to a file.
- `en0packet.pcap`: The output file containing captured packets.

The `.pcap` file can later be analyzed using tcpdump or Wireshark.

## 5. Read Packets from a PCAP File

```bash
tcpdump -r en0packet.pcap
```

**Description:**

Reads and displays packets from a previously saved PCAP file.

- `-r`: Reads packets from a capture file.
- `en0packet.pcap`: The input PCAP file.

This command is useful for analyzing previously captured network traffic without capturing packets again.

## Summary

| Command | Description |
|---|---|
| `tcpdump -h` | Display help information |
| `tcpdump -D` | List available network interfaces |
| `tcpdump -i en0 --print` | Capture and display packets |
| `tcpdump -i en0 -w en0packet.pcap` | Capture and save packets |
| `tcpdump -r en0packet.pcap` | Read packets from a PCAP file |

**Note:** Packet capture may require root or administrator privileges. On Linux and macOS, you may need to run tcpdump with `sudo`.

Example:

```bash
sudo tcpdump -i en0
```
