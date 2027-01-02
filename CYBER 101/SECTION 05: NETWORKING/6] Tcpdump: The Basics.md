# **🐧 Tcpdump: The Basics**

# **Task 1 – Introduction**

## **🌐 Why Capture Network Traffic?**

- When studying networking protocols, we usually don't see the actual communication happening behind user interfaces.
- Many networking processes happen in the background without users noticing them.
- Examples:
  - Accessing local network resources without seeing an **ARP query**.
  - Accessing Internet services without seeing the **TCP three-way handshake**.
- Capturing network traffic helps us observe protocol communication and understand how networks work.
- Analysing packet captures is an effective way to study networking protocols.

## **🛠️ What is Tcpdump?**

- **Tcpdump** is a command-line network packet analyser.
- It is used to capture and analyse network traffic.
- Tcpdump and its `libpcap` library are written in **C and C++**.
- They were released for Unix-like systems in the late 1980s or early 1990s.
- They are known for:
  - High stability.
  - Optimal processing speed.
- The `libpcap` library is the foundation of several other networking tools.
- It was also ported to Microsoft Windows as **WinPcap**.

## **📚 Learning Objectives**

In this room, you will learn the basics of using Tcpdump:

1. **Capture Packets:** Capture network packets and save them to a file.
2. **Filter Packets:** Apply filters to capture specific packets.
3. **Display Packets:** Control how captured packets are displayed.

<img width="1597" height="358" alt="image" src="https://github.com/user-attachments/assets/9576b18c-5724-4715-a2b1-f6efc30e482c" />

----------------------------

# **🐧 Task 2 – Basic Packet Capture**

## **🌐 Specify the Network Interface**

- A network interface is the connection point through which a device communicates with a network.
- Use the `-i` option to specify which network interface Tcpdump should listen to.
- You can capture traffic from:
  - A specific interface, such as `eth0`.
  - All available interfaces using `any`.

**Syntax:**

```bash
tcpdump -i INTERFACE
```

**Examples:**

```bash
tcpdump -i eth0
tcpdump -i any
```

### **🔍 Find Available Network Interfaces**

\- Use `ip address show` or its short form `ip a s` to list available network interfaces.

```bash
ip address show
```

or

```bash
ip a s
```
<img width="1243" height="246" alt="image" src="https://github.com/user-attachments/assets/90c631ba-dff3-4499-bf01-cf891c340ee9" />


\- Common interfaces:

- `lo` – Loopback interface.
- `eth0` – Ethernet interface.
- `ens5` – Network interface.
- `wlo1` – Wi-Fi interface.

## **💾 Save the Captured Packets**

- Use the `-w` option to save captured packets into a file.
- The file extension is commonly `.pcap`.
- Saved packet captures can be analysed later using tools like Wireshark.
- When using `-w`, packets are written to the file instead of being displayed continuously on the terminal.

**Syntax:**

```bash
tcpdump -w FILE
```

**Example:**

```bash
tcpdump -i eth0 -w capture.pcap
```

\- Capturing continues until manually stopped using `CTRL + C`.

## **📂 Read Captured Packets from a File**

- Use the `-r` option to read packets from an existing capture file.
- Useful for:
  - Studying protocol behaviour.
  - Applying filters to previously captured traffic.
  - Investigating network attacks from saved packet captures.

**Syntax:**

```bash
tcpdump -r FILE
```

**Example:**

```bash
tcpdump -r capture.pcap
```

## **🔢 Limit the Number of Captured Packets**

- Use the `-c` option to specify the number of packets to capture.
- Without `-c`, capturing continues until manually interrupted using `CTRL + C`.

**Syntax:**

```bash
tcpdump -c COUNT
```

**Example:**

```bash
tcpdump -i eth0 -c 10
```

<img width="1536" height="451" alt="image" src="https://github.com/user-attachments/assets/23751fe8-ddf2-47c4-b081-f2324eecc097" />

\- Captures only 10 packets.

## **🚫 Don't Resolve IP Addresses and Port Numbers**

By default, Tcpdump resolves IP addresses and port numbers into readable names wherever possible.

### `-n`**&#x20;Option**

- Prevents IP address resolution into domain names.
- Displays numerical IP addresses.

```bash
tcpdump -i eth0 -n
```

### `-nn`**&#x20;Option**

- Prevents both IP address and port number resolution.
- Displays numerical IP addresses and port numbers.

```bash
tcpdump -i eth0 -nn
```

**Example:**

- Port `80` may otherwise be displayed as `http`.
- Using `-nn` keeps it as `80`.

## **🔎 Produce More Verbose Output**

- Use `-v` to display additional packet details.
- It provides information such as:
  - Time to Live (TTL).
  - Identification.
  - Total packet length.
  - IP options.
- Verbosity can be increased further:

| Option | Description                |
| ------ | -------------------------- |
| `-v`   | Slightly verbose output.   |
| `-vv`  | More verbose output.       |
| `-vvv` | Even more detailed output. |

Refer to the manual using:

```bash
man tcpdump
```

## **📋 Summary of Tcpdump Commands**

| Command                | Explanation                                       |
| ---------------------- | ------------------------------------------------- |
| `tcpdump -i INTERFACE` | Captures packets on a specific network interface. |
| `tcpdump -w FILE`      | Saves captured packets to a file.                 |
| `tcpdump -r FILE`      | Reads packets from a capture file.                |
| `tcpdump -c COUNT`     | Captures a specific number of packets.            |
| `tcpdump -n`           | Prevents IP address resolution.                   |
| `tcpdump -nn`          | Prevents IP address and port number resolution.   |
| `tcpdump -v`           | Displays verbose packet information.              |

## **💻 Practical Examples**

**1. Capture and display 50 packets with verbose output:**

```bash
tcpdump -i eth0 -c 50 -v
```

- `eth0` – Ethernet interface.
- `-c 50` – Captures 50 packets.
- `-v` – Displays additional packet details.

**2. Capture Wi-Fi traffic and save it to a file:**

```bash
tcpdump -i wlo1 -w data.pcap
```

- `wlo1` – Wi-Fi interface.
- `-w data.pcap` – Saves captured packets.
- Continues until stopped using `CTRL + C`.

**3. Capture traffic on all interfaces without resolving addresses or ports:**

```bash
tcpdump -i any -nn
```

- `any` – Captures traffic on all available interfaces.
- `-nn` – Displays numerical IP addresses and port numbers.

---------------------------

<img width="832" height="196" alt="image" src="https://github.com/user-attachments/assets/730e1420-4744-4b72-a218-0b604c2c45ef" />

---------------------------------

# **🐧 Task 3 – Filtering Expressions**

## **🔍 What are Filtering Expressions?**

- Tcpdump uses filtering expressions to capture only the packets we are interested in.
- Capturing all network traffic is often unnecessary because a network interface can receive a large number of packets.
- Filters help analysts focus on specific hosts, ports and protocols.
- Packet filtering can be done using:
  1. Host filtering
  2. Port filtering
  3. Protocol filtering
  4. Logical operators

## **🖥️ Filtering by Host**

- Used to capture packets exchanged with a specific IP address or hostname.
- Use `host IP` or `host HOSTNAME`.

**Syntax:**

```bash
tcpdump host IP
tcpdump host HOSTNAME
```

<img width="1535" height="506" alt="image" src="https://github.com/user-attachments/assets/4dddfaeb-f7ae-46aa-9258-486ef5130e7d" />


- Captures packets exchanged with `example.com`.
- `-w http.pcap` saves the captured packets into a file.
- Packet capturing requires root privileges or `sudo`.

### **Source Host Filtering**

\- Captures packets originating from a specific source IP or hostname.

```bash
tcpdump src host IP
```

Example:

```bash
tcpdump src host 192.168.1.10
```

### **Destination Host Filtering**

\- Captures packets sent to a specific destination IP or hostname.

```bash
tcpdump dst host IP
```

Example:

```bash
tcpdump dst host 192.168.1.10
```

---------------------
## **🔌 Filtering by Port**

- Used to capture packets exchanged through a specific port number.
- Example: DNS uses UDP and TCP port `53` by default.

**Syntax:**

```bash
tcpdump port PORT_NUMBER
```

**Example: Capture DNS traffic**

```bash
sudo tcpdump -i ens5 port 53 -n
```

- `-i ens5` – Listens on the `ens5` interface.
- `port 53` – Captures traffic to or from port 53.
- `-n` – Prevents IP address resolution.

<img width="1256" height="515" alt="image" src="https://github.com/user-attachments/assets/91203d17-3cfc-4763-86e7-d9f024f92741" />

### **Source Port Filtering**

\- Captures packets originating from a specific source port.

```bash
tcpdump src port PORT_NUMBER
```

### **Destination Port Filtering**

\- Captures packets sent to a specific destination port.

```bash
tcpdump dst port PORT_NUMBER
```

## **🌐 Filtering by Protocol**

- Used to capture packets belonging to a specific network protocol.
- Common protocol filters include:

| Protocol | Purpose                  |
| -------- | ------------------------ |
| `ip`     | IPv4 packets             |
| `ip6`    | IPv6 packets             |
| `tcp`    | TCP packets              |
| `udp`    | UDP packets              |
| `icmp`   | ICMP packets             |
| `arp`    | ARP requests and replies |

**Example: Capture ICMP traffic**

```bash
sudo tcpdump -i ens5 icmp -n
```

- Captures ICMP packets.
- ICMP Echo Request and Echo Reply may indicate someone is using the `ping` command.
- ICMP Time Exceeded messages might indicate the use of `traceroute`.

<img width="1318" height="508" alt="image" src="https://github.com/user-attachments/assets/092daec7-fe95-45b9-b8d3-5b9c1775885e" />

**Example: Read only ARP packets from a capture file**

```bash
tcpdump -r traffic.pcap -n arp
```

<img width="906" height="176" alt="image" src="https://github.com/user-attachments/assets/071a2a59-b46d-4e9b-8dde-cdd6df49adab" />

- `-r traffic.pcap` – Reads packets from the capture file.
- `-n` – Prevents IP address resolution.
- `arp` – Displays only ARP packets.

## **🔗 Logical Operators**

Tcpdump supports three logical operators to combine filtering conditions.

### **1. AND (**`and`**)**

\- Captures packets only when **both conditions are true**.

```bash
tcpdump host 1.1.1.1 and tcp
```

\- Captures TCP traffic exchanged with host `1.1.1.1`.

### **2. OR (**`or`**)**

\- Captures packets when **either condition is true**.

```bash
tcpdump udp or icmp
```

\- Captures UDP or ICMP traffic.

### **3. NOT (**`not`**)**

\- Captures packets when the specified condition is **not true**.

```bash
tcpdump not tcp
```

- Captures all packets except TCP packets.
- Results may include UDP, ICMP and ARP packets.

## **📋 Summary of Filtering Commands**

| Command                        | Explanation                          |
| ------------------------------ | ------------------------------------ |
| `tcpdump host IP`              | Filters packets by IP address.       |
| `tcpdump host HOSTNAME`        | Filters packets by hostname.         |
| `tcpdump src host IP`          | Filters packets by source host.      |
| `tcpdump dst host IP`          | Filters packets by destination host. |
| `tcpdump port PORT_NUMBER`     | Filters packets by port number.      |
| `tcpdump src port PORT_NUMBER` | Filters by source port.              |
| `tcpdump dst port PORT_NUMBER` | Filters by destination port.         |
| `tcpdump PROTOCOL`             | Filters packets by protocol.         |

## **💻 Practical Examples**

**1. Capture SSH traffic on all interfaces:**

```bash
tcpdump -i any tcp port 22
```

- `any` – Listens on all interfaces.
- `tcp port 22` – Captures TCP traffic using port 22 (SSH).

**2. Capture NTP traffic on Wi-Fi:**

```bash
tcpdump -i wlo1 udp port 123
```

- `wlo1` – Wi-Fi interface.
- `udp port 123` – Captures UDP traffic using port 123 (Network Time Protocol).

**3. Capture HTTPS traffic related to example.com:**

```bash
tcpdump -i eth0 host example.com and tcp port 443 -w https.pcap
```

- `-i eth0` – Listens on Ethernet interface.
- `host example.com` – Filters traffic exchanged with example.com.
- `tcp port 443` – Filters TCP traffic using port 443.
- `-w https.pcap` – Saves captured packets to a file.

## **📂 Reading Packets from a Capture File**

- Use `-r FILE` to read previously captured packets.
- You can combine it with filters to inspect specific traffic.

**Example: Display the first five packets**

```bash
tcpdump -r traffic.pcap -c 5 -n
```

- `-r traffic.pcap` – Reads the capture file.
- `-c 5` – Displays five packets.
- `-n` – Prevents IP address resolution.

## **🔢 Count Packets Using&#x20;**`wc`

- The `wc` command can count lines in Tcpdump output.
- Use the pipe operator (`|`) to pass Tcpdump output to `wc`.

**Example:**

```bash
tcpdump -r traffic.pcap src host 192.168.124.1 -n | wc
```

Output:

<img width="906" height="176" alt="image" src="https://github.com/user-attachments/assets/23d93941-0796-4b3f-b8b4-6866e47aef5d" />

- The first number (`910`) represents the number of lines/packets in the output.
- The second number represents the total words.
- The third number represents the total bytes.
- `-n` avoids unnecessary delays caused by IP address lookups.
- Reading packets from an existing PCAP file does not require root privileges.

## **🧠 Quick Revision**

| Requirement                | Command       |
| -------------------------- | ------------- |
| Filter by host             | `host IP`     |
| Filter by source host      | `src host IP` |
| Filter by destination host | `dst host IP` |
| Filter by port             | `port 53`     |
| Filter by source port      | `src port 53` |
| Filter by destination port | `dst port 53` |
| Filter by TCP              | `tcp`         |
| Filter by UDP              | `udp`         |
| Filter by ICMP             | `icmp`        |
| Combine both conditions    | `and`         |
| Either condition           | `or`          |
| Exclude a condition        | `not`         |
| Count output lines         | `\\| wc`      |

