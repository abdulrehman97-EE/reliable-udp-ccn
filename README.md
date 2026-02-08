# Reliable UDP (RUDP) Transport Protocol

**Course Project:** Computer and Communication Networks

## Project Overview
This project implements a **Reliable Data Transport (RDT)** protocol on top of the connectionless User Datagram Protocol (UDP).

Developed for the **Computer and Communication Networks** course, this implementation adds a custom reliability layer in application logic, simulating TCP-like features such as **Acknowledgement (ACK)**, **Negative Acknowledgement (NACK)**, and **Packet Reordering**—essential concepts in low-level embedded networking.

**Key Features:**
* **Reliability:** Implements Stop-and-Wait and Sliding Window mechanisms.
* **Error Recovery:** Uses NACKs to request retransmission of specific missing packets.
* **Ordering:** Buffers out-of-order packets and sorts them (bubble sort) before processing.
* **Flow Control:** Negotiates window size between Sender and Receiver at connection start.

## Protocol Architecture

### Communication Flow
The protocol follows a strictly defined handshake and transfer sequence:

1.  **Handshake:** Sender requests `Window Size` from Receiver.
2.  **Data Transmission:** Packets are sent in bursts according to the window size (e.g., 5-10 packets).
3.  **Verification:**
    * Receiver checks Sequence Numbers against a Master Counter.
    * **ACK:** Sent if all packets in window are received.
    * **NACK:** Sent if a gap in sequence numbers is detected (e.g., received 1, 3 -> NACK 2).
4.  **Teardown:** Sender transmits `FIN` to close the connection.

## 📂 Code Structure
* `sender.py`: Implements the client-side logic. Breaks files into 500-byte chunks, attaches sequence headers, and handles retransmission requests.
* `receiver.py`: Implements the server-side logic. buffers incoming packets, reorders them based on sequence ID, and writes the reconstructed file to disk.

## 👥 Contributors
* **Abdul Rehman**
* **Sardar Hassan**
