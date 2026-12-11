
# Smart University Library & AI-Enabled Digital Knowledge Hub

This computer networking final project uses Cisco Packet Tracer to model a network for a smart university library and an AI-enabled digital knowledge hub. The included simulation lets you explore the network topology, inspect device configurations, and observe how traffic moves between devices.

## Team Members

Group 1

- Aisyah Putriarta Lenggu (2510512049)
- Shabrina Hikmah Shafiyyah (2510512144)
- Najwa Aulia (2510512129)
- Maulida Nabil Alifah (2510512138)

## Network topology

![Cisco Packet Tracer logical topology showing the public, staff, server, and management VLANs](network-topology.png)

- **VLAN 10 · Public** (`192.168.10.0/23`) gives students, lecturers, and guests access to the library portal and public catalogue from public PCs or Wi-Fi.
- **VLAN 20 · Staff** (`192.168.20.0/24`) gives librarians access to the public portal and the staff application for loans, returns, and collection management.
- **VLAN 30 · Servers** (`192.168.30.0/24`) hosts SRV1 for the library portal and DNS, and SRV2 for the staff application.
- **VLAN 99 · Management** (`192.168.99.0/24`) gives IT administrators a dedicated network for managing devices from PC-ADMIN.

## Open the project in Cisco Packet Tracer

1. Install Cisco Packet Tracer for your operating system. [Cisco Networking Academy installation guide](https://community.cisco.com/kxiwq67737/attachments/kxiwq67737/6016-discussions-lan-switching-routing/551467/2/Cisco_Packet_Tracer_Download_and_Installation_Instructions.pdf)
2. Open the [project file](SMART%20UNIVERSITY%20LIBRARY%20%26%20AI-ENABLED%20DIGITAL%20KNOWLEDGE%20HUB.pkt) on GitHub and select **Download raw file** to save the .pkt file.
3. Launch Cisco Packet Tracer and sign in if prompted.
4. Select **File → Open**, browse to the downloaded .pkt file, and select **Open**.
5. Use the **Logical** workspace to view the topology. Select a device to inspect it, or switch to **Simulation** mode to follow packets through the network.

If Packet Tracer reports a version mismatch, try opening the file with an updated version of the application.

## Project presentation

[Download the final project presentation (PDF)](Computer%20Network%20Final%20Project%20PPT.pdf)

