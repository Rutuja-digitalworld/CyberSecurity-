# Search Skills

# Task 1: Introduction

- This room explains how to use popular websites and specialised services to gather information for cybersecurity purposes, both offensive and defensive.
- Finding the right information is important when:
  - Searching for vulnerabilities and exploits.
  - Understanding how cybersecurity tools work.
  - Tracking threat actors.
  - Finding technical documentation and resources.
- Using the internet and its resources effectively is a critical skill in cybersecurity.
- Knowing **where to search** is just as important as knowing **what to search for**.
------------------------------
# **Task 2: Shodan (TryScanMe)**

<img width="1223" height="551" alt="image" src="https://github.com/user-attachments/assets/cad7f229-e198-4546-95ea-8da76e4170d0" />

- Shodan is a search engine for the Internet of Things (IoT).
- It continuously scans the internet to discover devices and services with public network connections, such as:
  - Networking equipment
  - Industrial control systems
  - Traffic cameras
  - Web servers

* Example: Searching `apache 2.4.1` displays servers running that version, organised by country, organisation, and port.
* This information is useful during penetration testing and vulnerability assessments, especially when checking for known CVEs.

**Shodan Search Filters**

| Filter     | Description                                        | Example                 |
| ---------- | -------------------------------------------------- | ----------------------- |
| `country`  | Filters results by country code.                   | `country:IE`            |
| `port`     | Filters results by port number or range.           | `port:22`               |
| `org`      | Filters results by organisation or ASN identifier. | `AS7224`                |
| `hostname` | Matches a specific hostname or domain.             | `hostname:fakebank.thm` |

**Practical:**

1. Search for `apache` in the TryScanMe search bar.
<img width="911" height="620" alt="image" src="https://github.com/user-attachments/assets/d35b687b-427f-445d-b48c-e7dc49ca0902" />

3. Review the first entry in the results.
<img width="916" height="913" alt="image" src="https://github.com/user-attachments/assets/c03108a7-c4ea-4940-a401-31fd37d6c8ad" />

4. Use the displayed information to answer the question.

<img width="660" height="262" alt="image" src="https://github.com/user-attachments/assets/c6d23f44-c2d8-4d0d-b198-31c2a419a2fa" />

------------------------

# **Task 3: VirusTotal (TryDetectMe)**

- VirusTotal collects results from over **70 antivirus engines and website scanners** in a single interface.
- You can submit the following for analysis:
  - Files
  - URLs
  - Domains
  - File hashes

* VirusTotal checks whether antivirus engines and security scanners have identified the submitted item as malicious.
* It is commonly used by the blue teaming community to:
  - Analyse suspicious files and links.
  - Check whether a file or URL is malicious.
  - Gather intelligence about new threats.
* VirusTotal is not foolproof, so its results should not be treated as a guarantee that a file is safe.

**Practical:**

1. Search for the file `invoice_payment.exe` on TryDetectMe.
  <img width="917" height="672" alt="image" src="https://github.com/user-attachments/assets/f9213141-69e6-4ebf-a6e6-99b7b6b4b50c" />

3. Review the information provided.
4. Check the list of security vendors that have identified the file as dangerous.
5. Note the total count displayed at the top of the page.
<img width="846" height="850" alt="image" src="https://github.com/user-attachments/assets/9cd197d1-2ed7-493d-9c49-7e8a95606089" />
<img width="648" height="310" alt="image" src="https://github.com/user-attachments/assets/a1e164ce-61bb-41e3-a3af-21df65bb2ddb" />

------------------------

# **Task 4: Vulnerability Databases (CVE)**

- **CVE (Common Vulnerabilities and Exposures)** is a standard system used to identify and document publicly known cybersecurity vulnerabilities.
- Each confirmed vulnerability is assigned a unique identifier in the format `CVE-YEAR-NUMBER`.
- Example: `CVE-2025-55182`

<img width="1022" height="666" alt="image" src="https://github.com/user-attachments/assets/5a2696c2-e80b-4083-b8eb-565f6336556d" />

<img width="1355" height="320" alt="image" src="https://github.com/user-attachments/assets/b39ba325-af7e-4daa-8903-0f604a668b23" />

\- Some vulnerabilities are given special names, such as:

- Heartbleed
- React2Shell
- Log4Shell

**CVSS (Common Vulnerability Scoring System)** is used to score vulnerabilities based on different factors:

- **Impact:** What damage can the vulnerability cause?
- **Complexity:** How difficult is it to exploit the vulnerability?
- **Availability:** How likely is it that someone can exploit it?

* Organisations use CVSS scores to prioritise risks and address the highest-scoring vulnerabilities first.
* CVE identifiers provide a common reference for vendors, researchers, security tools, and documentation.
* Websites like ExploitDB collect vulnerability information along with **Proof of Concepts (PoCs)**, which are scripts used to demonstrate vulnerabilities.

**Practical:**

1. Search the Vulnerability Database for `CVE-2026-1337`.
<img width="923" height="582" alt="image" src="https://github.com/user-attachments/assets/a788883e-464b-4af1-9ebb-a9723e36f109" />

2. Review the vulnerability details.
<img width="882" height="853" alt="image" src="https://github.com/user-attachments/assets/1bf65dc8-0d24-463e-ba1c-d086d965e433" />

3. Find its CVSS score.
<img width="811" height="242" alt="image" src="https://github.com/user-attachments/assets/a20af1f2-8386-4072-96d6-93e0d18f2475" />

--------------------------
# **Task 5: Technical Documentation (MAN)**

**Product and Tool Documentation**

- Every major cybersecurity tool or platform provides its own documentation.
- Official documentation is generally the most reliable and up-to-date source compared to third-party tutorials.
- When troubleshooting unexpected behaviour or learning how to use a tool, always check the official documentation first.

<img width="875" height="397" alt="image" src="https://github.com/user-attachments/assets/cc84d009-9d1b-4b7a-821f-8eee746e4240" />

**Linux MAN Pages**

- **MAN** stands for Manual.
- Linux MAN pages provide documentation for commands and command-line tools directly within the terminal.
- They explain how commands work, their syntax, available options, and usage examples.
- To view the manual page of a command, use:

`man <command>`

\- Example:

`man nc`

\- `nc` (Netcat) is a tool used to establish TCP and UDP connections and listen for incoming connections.

**Practical:**

1. Search the MAN pages for `nc` (Netcat).
<img width="888" height="821" alt="image" src="https://github.com/user-attachments/assets/68e0d1e5-1ac5-4b06-9ee1-253c57bea296" />

2. Find the example command for opening a connection to `host.example.com` on port `42`.
3. Copy and paste the command shown at the bottom of the output.
<img width="897" height="337" alt="image" src="https://github.com/user-attachments/assets/a00b716b-bc39-4221-bfa9-c99dd1499905" />
<img width="465" height="252" alt="image" src="https://github.com/user-attachments/assets/9a9c2e05-8383-4728-a43f-f40d12a1ab07" />

---------------------

# **Task 6: GitHub**

- GitHub is a useful resource for staying updated on the latest cybersecurity threats and vulnerabilities.
- Security researchers publish the following on GitHub:
  - Proof-of-Concept (PoC) code.
  - Exploitation tools.
  - Detailed technical reports.

* These resources are often published faster than information available through official channels.
* Searching for a CVE identifier (e.g., `CVE-2026-1337`) on GitHub can help find:
  - Repositories containing PoC code.
  - Vulnerability scanner scripts.
  - Detailed vulnerability analysis.

**Important:**

- Not all PoCs are reliable.
- Some may be incomplete or intentionally flawed.
- Some PoC repositories may contain malicious code.
- Always verify the code before executing it.

**Practical:**

1. Search the repository for the fictional CVE `CVE-2026-1337`.
2. Read the README file to understand the vulnerability.
3. Identify the script used to demonstrate the vulnerability.
<img width="888" height="852" alt="image" src="https://github.com/user-attachments/assets/552e2ccb-b1f6-44ab-bd24-a66564c3f829" />

<img width="781" height="233" alt="image" src="https://github.com/user-attachments/assets/e5311474-0140-4c12-b5f9-d3887bf9c0c2" />
