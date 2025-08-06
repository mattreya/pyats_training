# GNS3 Setup Walkthrough for pyATS Network Lab

This walkthrough guides you through setting up a four-device network topology (R1, R2, SW1, SW2) in GNS3 using a Cisco IOS 3725 image.

**Assumptions:**

*   You have GNS3 installed and running (either local or remote server).
*   You have a Cisco IOS 3725 image imported into GNS3 (e.g., `c3725-adventerprisek9-mz.124-15.T14.bin`).

---

## Steps:

1.  **Start GNS3 and Create a New Project:**
    *   Open GNS3.
    *   Go to `File > New blank project`.
    *   Give your project a name (e.g., `pyats_network_lab`) and click `OK`.

2.  **Add Router Devices:**
    *   In the GNS3 toolbar on the left, click on the "Routers" icon (the one that looks like a router).
    *   Drag and drop four instances of your `Cisco 3725` router into the topology workspace.

3.  **Rename Devices and Assign Symbols (Optional but Recommended):**
    *   Right-click on each device and select `Change symbol` and `Change hostname`.
    *   Rename them as follows:
        *   `Router 1` -> `R1` (keep router symbol)
        *   `Router 2` -> `R2` (keep router symbol)
        *   `Router 3` -> `SW1` (change symbol to a switch, e.g., `Ethernet_Switch`)
        *   `Router 4` -> `SW2` (change symbol to a switch, e.g., `Ethernet_Switch`)
    *   *Note:* Even though SW1 and SW2 are 3725 routers, we're using them as simulated switches. You'll configure them with switch-like commands.

4.  **Connect the Devices:**
    *   Click on the "Add a link" icon (the cable icon) in the GNS3 toolbar.
    *   Click on `R1`, then select `FastEthernet0/0`.
    *   Click on `R2`, then select `FastEthernet0/0`. (This connects R1-R2)
    *   Click on `R1`, then select `FastEthernet0/1`.
    *   Click on `SW1`, then select `FastEthernet0/1`. (This connects R1-SW1)
    *   Click on `R2`, then select `FastEthernet0/1`.
    *   Click on `SW2`, then select `FastEthernet0/1`. (This connects R2-SW2)
    *   *Optional:* Add a link between `SW1` and `SW2` if you want to test trunking or inter-switch connectivity. For example:
        *   Click on `SW1`, then select `FastEthernet0/2`.
        *   Click on `SW2`, then select `FastEthernet0/2`.

5.  **Start the Devices:**
    *   Click the "Start/Resume all devices" button (the green play icon) in the GNS3 toolbar.
    *   Wait for all devices to boot up. You'll see their status change to green.

6.  **Load Configurations onto Devices:**
    *   **For each device (R1, R2, SW1, SW2):**
        *   Right-click on the device in the GNS3 workspace.
        *   Select `Console`. This will open a terminal window (e.g., PuTTY, SecureCRT, or GNS3's built-in console) connected to the device's CLI.
        *   Once the device has booted and you are at the `Router>` or `Switch>` prompt, enter privileged EXEC mode: `enable`
        *   Enter global configuration mode: `configure terminal`
        *   Now, you need to paste the content of the respective `.txt` configuration file (e.g., `r1_config.txt` for R1) into the console.
            *   Open the `r1_config.txt` file (and others) from `/home/matt/PycharmProjects/pyats_training/network_lab` in a text editor.
            *   Copy the entire content of the file.
            *   Paste it into the GNS3 console window for the corresponding device.
        *   After pasting, type `end` to exit configuration mode.
        *   Save the configuration: `copy running-config startup-config` (press Enter to confirm filename).

---

Once you've completed these steps, your GNS3 topology will be set up with the four devices and their initial configurations. You can then proceed with your pyATS testing.
