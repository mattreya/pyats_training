# pyATS Training Lab

This repository contains resources for a pyATS training lab, focusing on automated network testing. It includes configuration files for a sample network topology and a walkthrough for setting up this topology in GNS3.

## Network Topology

The lab utilizes the following network topology:

*   **R1 (Router):** Connected to R2 and SW1.
*   **R2 (Router):** Connected to R1 and SW2.
*   **SW1 (Switch):** Connected to R1.
*   **SW2 (Switch):** Connected to R2.

This setup allows for testing various network functionalities, including device connectivity, interface status, routing protocols (OSPF), and VLAN configurations.

## Configuration Files

Device configuration files are located in the `network_lab/` directory:

*   `network_lab/r1_config.txt`
*   `network_lab/r2_config.txt`
*   `network_lab/sw1_config.txt`
*   `network_lab/sw2_config.txt`

## GNS3 Setup

For instructions on how to set up this network topology in GNS3, refer to the `walkthrough.md` file:

*   `walkthrough.md`

## Getting Started with pyATS

Once the GNS3 topology is set up and devices are configured, you can use pyATS to perform automated tests. This typically involves:

1.  **Creating a Testbed File:** Defining your devices, their connection details, and credentials.
2.  **Writing Test Scripts:** Using pyATS APIs to connect to devices, execute commands, and verify output.
3.  **Running Tests:** Executing your test scripts to automate verification.

Further pyATS examples and test scripts can be added to this repository as the training progresses.
