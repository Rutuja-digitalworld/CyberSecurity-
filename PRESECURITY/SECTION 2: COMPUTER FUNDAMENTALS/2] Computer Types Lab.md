<img width="1063" height="748" alt="Screenshot 2026-12-19 003354" src="https://github.com/user-attachments/assets/00e6b2f3-02f5-47d4-af32-0cb705e86171" />
# **Computer Types – TryHackMe Lab Notes**

## **1. Case Briefing**

- Investigate the office security breach.
- Five evidence files are sent through email.
- Select the correct computer/device for each task.
- Process evidence and recover all 5 clues.

**Clues to find:**

1. Attack Started
2. IP Address
3. Alias
4. Geolocation
5. Device Serial Number

## **2. Task 1 – Identify Attack Time**

- Open the Case File and examine the recovered evidence.
- Identify the time when the attack started.
- Add the recovered clue to the case file.



Clue 1

**Attack Time: 21:43**



## **3. Task 2 – Search the Network Log**

**Device required: Server**

Steps:

1. Open the email – *Search the network log*.
2. Select the Server (manages office network logs).
3. Open the terminal.
4. Copy and execute:

```
grep "21:43" /var/log/network.log
```

5. Check the output for the hacker's IP address.
6. Click **Add to case file**.



Clue 2

**Hacker IP: 197.45.82.16**



## **4. Task 3 – Recover Browser Profile**

**Device required: Laptop**

Steps:

1. Open the email – *Recover browser profile*.
2. Go to the damaged computer in the meeting room.
3. Select the Laptop and click **Pick up**.
4. Open SSD Recovery.
5. Click **Recover**.
6. Open the recovered `evidence_alias.txt` file.
7. Find the hacker's alias.
8. Add it to the case file.



Clue 3

**Hacker Alias: GHOST FOX**



## **5. Task 4 – Recover Geolocation**

**Device required: Desktop**

Steps:

1. Open the geolocation evidence task.
2. Select the Desktop.
3. Open the recovered image using Image Rebuilder.
4. Click the repair option.
5. Wait for image reconstruction to complete.
6. Check the recovered image for location details.
7. Add the clue to the case file.



Clue 4

**Location: Rotterdam**



## **6. Task 5 – Scan QR Code**

**Device required: Mobile**

Steps:

1. Open the email – *Scan QR code*.
2. Select the Mobile device.
3. Click **Open camera**.
4. Scan the QR code attached to the case file.
5. Open the information stored inside.
6. Find the hacker's machine serial number.
7. Add the clue to the case file.



Clue 5

**Device Serial Number: 4XJ-0117-RTD**



## **7. Final Evidence Board**

5/5 Clues Found

| Evidence      | Recovered Information |
| ------------- | --------------------- |
| Attack Start  | 21:43                 |
| IP Address    | 197.45.82.16          |
| Alias         | GHOST FOX             |
| Geolocation   | Rotterdam             |
| Serial Number | 4XJ-0117-RTD          |

## **8. Types of Computers and Devices**

| Device         | Main Use                                 |
| -------------- | ---------------------------------------- |
| Laptop         | Emails, files and everyday work          |
| Mobile         | QR scanning, photos and portable tasks   |
| Desktop        | Office work and image recovery           |
| Workstation    | Heavy processing, rendering and analysis |
| Server         | File storage and network management      |
| Thermostat     | Temperature control                      |
| Digital Clock  | Displays time                            |
| Printer        | Printing and network connectivity        |
| Smart Speaker  | Voice commands and internet services     |
| Coffee Machine | Makes coffee                             |

## **9. IoT Device Disconnection**

The lab also demonstrates connected office devices.

1. **Printer:** Open printer settings and disconnect it from the network.
2. **Smart Speaker:** Disconnect the device from the internet/network.
3. **Thermostat:** Disconnect the device from the network.

**Remember:**

- IoT = Internet of Things.
- IoT devices connect to networks and exchange data.
- Examples: Smart speakers, printers and smart thermostats.

**Important commands to remember**

```
grep "21:43" /var/log/network.log
```

- `grep` – Searches for specific text.
- `"21:43"` – Searches for the specified time.
- `/var/log/network.log` – Network log file.
<img width="441" height="871" alt="Screenshot 2026-12-19 003518" src="https://github.com/user-attachments/assets/28a2da7e-2165-4965-bd38-95b5f4a70344" />
<img width="1008" height="741" alt="Screenshot 2026-12-19 003654" src="https://github.com/user-attachments/assets/2b959ab1-8ae6-41d4-bcdd-c402b377b3d1" />
<img width="1430" height="738" alt="Screenshot 2026-12-19 003707" src="https://github.com/user-attachments/assets/9113d9c7-8ba8-4dd2-b69b-fad5fa83c77b" />
<img width="472" height="887" alt="Screenshot 2026-12-19 003757" src="https://github.com/user-attachments/assets/49d7c067-b3cf-4f62-b8f5-2b9c80d4c73e" />
<img width="1252" height="828" alt="Screenshot 2026-12-19 003939" src="https://github.com/user-attachments/assets/1f3c606c-7370-43dd-ae4d-50a87eae27aa" />
<img width="1193" height="812" alt="Screenshot 2026-12-19 004006" src="https://github.com/user-attachments/assets/78d167c1-e5bf-4824-af0b-38fc44f42367" />
<img width="432" height="857" alt="Screenshot 2026-12-19 004256" src="https://github.com/user-attachments/assets/526a3d1b-a6ef-4df7-a95a-f3ce2a8ec4a2" />
<img width="1283" height="692" alt="Screenshot 2026-12-19 004309" src="https://github.com/user-attachments/assets/e6956b02-6de2-4047-acfe-2502efc76324" />
<img width="1891" height="895" alt="Screenshot 2026-12-19 004648" src="https://github.com/user-attachments/assets/432ec816-61ed-4c8c-9dbf-0e9a5735cf74" />
<img width="1020" height="502" alt="Screenshot 2026-12-19 004819" src="https://github.com/user-attachments/assets/beb267f3-8340-4294-b2f3-5bab8c3b57b8" />
<img width="1497" height="843" alt="Screenshot 2026-12-19 004857" src="https://github.com/user-attachments/assets/21e749c0-56b9-4376-912d-bf12e75ba86a" />
<img width="1032" height="717" alt="Screenshot 2026-12-19 004956" src="https://github.com/user-attachments/assets/a3972098-2d7f-478c-8e35-fedb200a0baf" />
<img width="993" height="737" alt="Screenshot 2026-12-19 005006" src="https://github.com/user-attachments/assets/6b2d9019-9700-4abc-8e07-e85069cec529" />
