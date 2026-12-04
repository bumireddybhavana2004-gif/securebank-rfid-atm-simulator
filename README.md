# securebank-rfid-atm-simulator
An LPC2148-based ATM Transaction Simulator using RFID and PIN authentication with UART communication between the microcontroller and a PC-based banking database. Supports balance enquiry, deposit, withdrawal, PIN change, mini-statement, and transaction logging using Embedded C.

# 🏦 SecureBank Terminal – RFID and PIN-Based ATM Transaction Simulator

<p align="center">

  **An Embedded C Based Smart ATM Simulation System Using LPC2148, RFID, UART and PC-Based Database Integration**

</p>

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [System Architecture](#-system-architecture)
4. [Block Diagram](#-block-diagram)
5. [Working Flowchart](#-working-flowchart)
6. [UART Communication Diagram](#-uart-communication-diagram)
7. [Hardware Requirements](#-hardware-requirements)
8. [Software Requirements](#-software-requirements)
9. [Features](#-features)
10. [Project Directory Structure](#-project-directory-structure)
11. [Working Principle](#-working-principle)
12. [UART Communication Protocol](#-uart-communication-protocol)
13. [Database Management](#-database-management)
14. [Compilation and Execution](#-compilation-and-execution)
15. [Applications](#-applications)
16. [Limitations and Future Enhancements](#-limitations-and-future-enhancements)
17. [Learning Outcomes](#-learning-outcomes)

---

## 🚀 Project Overview

**SecureBank Terminal** is an LPC2148 ARM7-based ATM transaction simulator developed using Embedded C and C programming.

The system uses RFID technology for card identification and PIN-based authentication to provide a secure login process.

The LPC2148 microcontroller communicates with a PC-based banking database through UART serial communication.

The PC application is developed using C programming and implements data management through structures, arrays, pointers, linked lists, and file handling.

After successful authentication, users can perform banking operations such as:

- Balance Enquiry
- Deposit
- Withdrawal
- PIN Change
- Mini Statement

The system demonstrates the integration of embedded hardware, serial communication, and PC-based database management.

## 🎯 Objectives

- To implement RFID-based user identification.
- To provide PIN-based user authentication.
- To interface RFID reader with LPC2148 using UART1.
- To establish UART communication between LPC2148 and PC using UART0.
- To implement banking operations using C programming.
- To manage user information using file handling.
- To maintain transaction records.
- To demonstrate embedded system and PC database integration.

---

## 🏗️ System Architecture

The project consists of two major modules.

### 1. Microcontroller Module

The microcontroller module is responsible for:

- Reading RFID card information.
- Receiving PIN input through a matrix keypad.
- Communicating with the PC through UART0.
- Receiving RFID data through UART1.
- Displaying messages through a 16x2 LCD.
- Controlling the ATM operation.

### 2. PC Database Module

The PC-side application is responsible for:

- Receiving requests from LPC2148.
- Validating RFID card numbers.
- Validating user PINs.
- Managing user account balances.
- Processing deposit and withdrawal operations.
- Updating user records.
- Maintaining transaction information.

---

## 📊 Block Diagram

The following block diagram represents the complete hardware and software architecture. ![Block Diagram](https://raw.githubusercontent.com/saikiran-vutkuru/secure-bank-terminal/main/block%20diagram.jpeg)



```mermaid
flowchart LR
    A["RFID Card"] --> B["RFID Reader"]
    B -->|UART1| C["LPC2148 Microcontroller"]

    D["4x4 Matrix Keypad"] --> C

    C --> E["16x2 LCD Display"]
    C --> F["Buzzer"]

    C <-->|UART0| G["MAX232 / Serial Interface"]
    G <-->|Serial Communication| H["PC / Linux System"]

    H --> I["C Banking Database"]
    I --> J["Users.txt"]
    I --> K["Transactions.txt"]

    classDef input fill:#D6EAF8,stroke:#2471A3,color:#154360,stroke-width:2px
    classDef controller fill:#F9E79F,stroke:#B7950B,color:#784212,stroke-width:3px
    classDef output fill:#D5F5E3,stroke:#229954,color:#145A32,stroke-width:2px
    classDef communication fill:#E8DAEF,stroke:#884EA0,color:#512E5F,stroke-width:2px
    classDef database fill:#FADBD8,stroke:#CB4335,color:#78281F,stroke-width:2px

    class A,B,D input
    class C controller
    class E,F output
    class G,H communication
    class I,J,K database
```

### Block Diagram Explanation

| Component | Description |
|---|---|
| RFID Card | Contains the user's identification number |
| RFID Reader | Reads the RFID card information |
| LPC2148 | Main microcontroller that controls the system |
| Matrix Keypad | Accepts PIN and transaction inputs |
| LCD Display | Displays authentication and transaction messages |
| Buzzer | Provides audio indication |
| UART0 | Communication between MCU and PC |
| UART1 | Communication between RFID reader and MCU |
| MAX232 | Provides voltage-level conversion where required |
| PC | Processes banking requests |
| Banking Database | Stores user and transaction records |

---

## 🔄 Working Flowchart

The following flowchart explains the complete ATM operation.

```mermaid
flowchart TD
    A(["START"]) --> B["Initialize LPC2148"]
    B --> C["Initialize LCD, Keypad, UART0 and UART1"]
    C --> D["Wait for RFID Card"]
    D --> E["Read RFID Card"]
    E --> F["Send Card Number to PC"]
    F --> G{"Valid Card?"}

    G -->|No| H["Display Invalid Card"]
    H --> D

    G -->|Yes| I["Enter PIN"]
    I --> J["Send PIN to PC"]
    J --> K{"PIN Correct?"}

    K -->|No| L["Display Invalid PIN"]
    L --> D

    K -->|Yes| M["Display ATM Menu"]
    M --> N{"Select Transaction"}

    N -->|Balance| O["Balance Enquiry"]
    N -->|Deposit| P["Enter Deposit Amount"]
    N -->|Withdrawal| Q["Enter Withdrawal Amount"]
    N -->|Exit| R["End Session"]

    O --> S["Process Request on PC"]
    P --> S
    Q --> S

    S --> T["Update Database"]
    T --> U["Send Response to LPC2148"]
    U --> V["Display Result on LCD"]
    V --> M

    R --> D

    classDef start fill:#A9DFBF,stroke:#196F3D,color:#145A32,stroke-width:2px
    classDef process fill:#D6EAF8,stroke:#2874A6,color:#154360,stroke-width:2px
    classDef decision fill:#F9E79F,stroke:#B7950B,color:#784212,stroke-width:2px
    classDef error fill:#F5B7B1,stroke:#C0392B,color:#78281F,stroke-width:2px
    classDef transaction fill:#D2B4DE,stroke:#7D3C98,color:#512E5F,stroke-width:2px

    class A,R start
    class B,C,D,E,F,I,J,M,S,T,U,V process
    class G,K,N decision
    class H,L error
    class O,P,Q transaction
```

---

## 📡 UART Communication Diagram

The system uses two UART communication interfaces.

- UART1: RFID Reader to LPC2148.
- UART0: LPC2148 to PC.

```mermaid
sequenceDiagram
    autonumber

    participant RFID as RFID Reader
    participant MCU as LPC2148
    participant PC as PC Database
    participant LCD as LCD Display

    rect rgb(214,234,248)
        RFID->>MCU: Send RFID Card Number
        MCU->>PC: Send Card Details via UART0
        PC->>PC: Validate Card
        PC-->>MCU: Card Validation Response
    end

    rect rgb(252,243,207)
        MCU->>MCU: Read PIN from Keypad
        MCU->>PC: Send PIN Details
        PC->>PC: Validate PIN
        PC-->>MCU: Authentication Response
    end

    rect rgb(213
