# **Task 1 – What Is Defensive Security?**

## **1. What is Defensive Security?**
<img width="552" height="386" alt="image" src="https://github.com/user-attachments/assets/741b81e6-dcb2-4222-afa4-8fffcb0b97ea" />

**Defensive Security** focuses on protecting systems, networks and data from cyberattacks.

It involves implementing security measures to:

- **Prevent:** Stop attacks before they happen.
- **Detect:** Identify suspicious activities and potential attacks.
- **Mitigate:** Reduce the impact of attacks.
- **Respond:** Take action when security incidents occur.

The main goal is to keep systems secure, available and protected.

## **2. Blue Team**

The **Blue Team** refers to cybersecurity professionals responsible for defending an organization's systems and networks.

Their responsibilities include:

- Understanding how attackers think and operate.
- Identifying critical infrastructure.
- Monitoring systems for suspicious activities.
- Finding security weaknesses.
- Applying security measures to protect systems.
- Responding to security incidents.

## **3. Visibility in Defensive Security**

**Visibility** means having a clear understanding of what is happening across systems and networks.

It helps defenders:

- Monitor network traffic.
- Identify suspicious activities.
- Detect potential threats.
- Understand system behaviour.
- Investigate security incidents.

## **4. CIA Triad**

Defensive Security follows the three main principles of the CIA Triad:

| Principle       | Meaning       | Description                                                                   |
| --------------- | ------------- | ----------------------------------------------------------------------------- |
| Confidentiality | Privacy       | Ensures that information is accessible only to authorized people.             |
| Integrity       | Accuracy      | Ensures that data remains accurate and is not modified without authorization. |
| Availability    | Accessibility | Ensures that systems and information remain accessible when needed.           |

## **5. Learning Objectives**

- Understand what defenders protect and why visibility matters.
- Identify important parts of a client's environment.
- Learn basic methods to protect systems and services.
- Build confidence in starting a defensive security journey.

--------------------------

# **Task 2 – Understanding Your Environment**
<img width="710" height="400" alt="image" src="https://github.com/user-attachments/assets/060fb181-8553-48ba-a2f2-9b5abe8783f6" />

## **1. What is Environment Visibility?**

Before protecting a system, defenders must understand what exists in the environment and how everything is connected.

**Visibility** means having a clear understanding of the organization's systems, devices, networks and activities.

**Example:** Just like city guards need to know the city's layout to protect it, defenders need to understand the organization's infrastructure to keep it secure.

<img width="1245" height="362" alt="image" src="https://github.com/user-attachments/assets/562cc4f9-fc0b-4dda-9905-33b5aa8f6094" />

## **2. What Can You Do as a Defender?**

Defenders organize their work around five foundational security concepts:

| Concept                  | Description                                                                                                           |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Prevention               | Putting security controls in place to stop attacks, such as firewalls, antivirus software and regular patching.       |
| Detection                | Monitoring systems and networks to identify suspicious activities using logs, alerts and security tools.              |
| Mitigation               | Limiting damage during an incident by blocking traffic, isolating affected systems or disabling compromised accounts. |
| Analysis                 | Investigating what happened, how it happened and which systems were affected by examining logs and evidence.          |
| Response and Improvement | Recovering from incidents and improving security defenses to prevent similar attacks in the future.                   |

## **3. What Is Your Scope?**

**Scope** refers to the systems, devices and networks that a defender is responsible for protecting within an organization or client's environment.

Defenders do not protect everything on the Internet. They focus on the organization's own infrastructure.

Examples include:

- **Devices:** Computers and other devices used by employees.
- **Servers:** Systems that host applications and store data.
- **Networks:** Connections that allow different systems and devices to communicate.

Before applying security measures, defenders must understand:

- What systems exist?
- What are they used for?
- How are they connected?
- Which systems need protection?

<img width="1498" height="556" alt="image" src="https://github.com/user-attachments/assets/5e4155a4-a1fa-41f4-a3c1-46323d693279" />

## Mapping Your City
Go ahead and click the View Site button below to open the static site in split view. In this exercise, you'll explore a city that represents your client's infrastructure to gain visibility into what systems exist, where they fit within the environment, and what needs to be protected. Investigate each part of the city and map it to its real-world infrastructure equivalent.

<img width="592" height="412" alt="image" src="https://github.com/user-attachments/assets/0dd2b8ab-d6d2-4521-81db-c4597fa33cef" />
<img width="920" height="907" alt="Screenshot 2026-12-25 110714" src="https://github.com/user-attachments/assets/e193bc52-eae9-49fc-9b36-d35d82da87c1" />
<img width="922" height="622" alt="Screenshot 2026-12-25 110738" src="https://github.com/user-attachments/assets/9650881c-321d-4ba3-927e-591aeee994d3" />
<img width="920" height="616" alt="Screenshot 2026-12-25 110847" src="https://github.com/user-attachments/assets/61c11696-ff31-4020-ab6a-a6d6064c228b" />
<img width="922" height="657" alt="Screenshot 2026-12-25 110905" src="https://github.com/user-attachments/assets/73895d9e-b236-4442-befa-3d3b1a61d221" />
<img width="907" height="692" alt="Screenshot 2026-12-25 110927" src="https://github.com/user-attachments/assets/c89200fc-0cd5-4d3e-a2ba-f5b63265fe0e" />
<img width="920" height="603" alt="Screenshot 2026-12-25 110954" src="https://github.com/user-attachments/assets/72ed7a7d-2377-4792-9cd3-f1aa9bcaf3e9" />

<img width="1518" height="437" alt="image" src="https://github.com/user-attachments/assets/3615a101-8cad-4a87-b809-fdcc39229575" />

------------------------------

# **Task 3 – Defending Your Environment**

## **1. Introduction**

After understanding and mapping the organization's infrastructure, defenders must identify possible weaknesses and apply security measures to protect systems.

A defender's responsibility is to:

- Understand what systems exist.
- Identify how attackers could misuse them.
- Apply security measures to reduce risks.

## **2. The Defender Mindset**

Defenders must understand how attackers think and how they can move from one compromised system to another.

Attackers often compromise one asset and then move to other systems to achieve their goals. This is called **Pivoting**.

### **Example of an Attack Chain**

1. An employee receives a malicious email attachment.
2. The attachment compromises the employee's workstation.
3. The attacker steals usernames and passwords.
4. The attacker accesses the mail server.
5. The attacker reaches sensitive data stored on a database server.

Each step creates an opportunity for defenders to detect and stop the attack.

## **3. Key Defender Principles**

| Principle             | Description                                                                                                |
| --------------------- | ---------------------------------------------------------------------------------------------------------- |
| Threat Anticipation   | Identify possible attack paths by asking "What if?" and thinking about how attackers could target systems. |
| Attack Awareness      | Understand common attack stages, attack chains and frameworks used by attackers.                           |
| Risk Prioritization   | Identify high-value systems and prioritize protecting the most critical assets.                            |
| Continuous Adaptation | Regularly update security defenses because threats, attack techniques and vulnerabilities keep changing.   |

## **4. Available Defenses – Tools to Protect Your Environment**

Defenders use multiple security tools and techniques to protect an organization's infrastructure.

**Layered Security:** Using multiple security measures together so that if one defense fails, other defenses can still protect the system.

**Example:**

- Locks on doors protect individual buildings.
- Guards at the entrance monitor who enters.
- Alarms inside buildings detect suspicious activities.

Similarly, cybersecurity uses multiple layers of protection. No single security tool can prevent every attack.

<img width="730" height="410" alt="image" src="https://github.com/user-attachments/assets/9285f8cd-bd9d-4e4e-8e6d-86386f1bc74b" />
<img width="1232" height="471" alt="image" src="https://github.com/user-attachments/assets/f026e7e4-0e00-4a1e-89fd-2d5565a77207" />

## Defending Your City

In the previous task, you mapped your client's infrastructure by identifying key components of their environment. Now it's time to shift from understanding the system to defending it. In this phase, you'll apply security controls to protect different parts of the city from potential threats. When you're ready, click View Site button below to continue.

<img width="495" height="321" alt="image" src="https://github.com/user-attachments/assets/69c3d73f-5aea-412c-ac89-ef3467111d8b" />

<img width="921" height="891" alt="Screenshot 2026-12-25 111754" src="https://github.com/user-attachments/assets/75e890c0-d98b-47e5-ada3-10896432cfa5" />
<img width="918" height="563" alt="Screenshot 2026-12-25 111827" src="https://github.com/user-attachments/assets/1f6f3060-e2a5-4ff8-90f2-ecc8f89b6017" />
<img width="892" height="537" alt="Screenshot 2026-12-25 111843" src="https://github.com/user-attachments/assets/3e466293-224f-4ba1-a40d-fc4488b6a0d3" />
<img width="913" height="543" alt="Screenshot 2026-12-25 111905" src="https://github.com/user-attachments/assets/7012907f-159f-492f-826c-e6febf0805ca" />
<img width="792" height="627" alt="Screenshot 2026-12-25 112035" src="https://github.com/user-attachments/assets/0dd56b8c-6382-4bbb-910b-73371775dc2c" />

<img width="1262" height="165" alt="image" src="https://github.com/user-attachments/assets/5f45f4a9-86c5-470a-bb23-723fe7ad15be" />
