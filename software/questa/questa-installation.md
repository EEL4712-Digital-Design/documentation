---
title: Installation
layout: default
parent: QuestaSim
grand_parent: Software
nav_order: 1
---

# Install QuestaSim on Windows

EEL 4712 uses Questa FPGA Starter Edition to simulate SystemVerilog designs. The standalone Questa installer can be run independently of Quartus.

## Install Questa FPGA Starter Edition

1. On the [Quartus Prime Lite 23.1.1 download page for Windows](https://www.altera.com/downloads/fpga-development-tools/quartus-prime-lite-edition-design-software-version-23-1-1-windows), download **Questa FPGA and Starter Editions** under **Quartus Software**. If the direct page fails to load, open [Altera’s Quartus Prime page](https://www.altera.com/products/software-tools/quartus-prime), select **Go to Download** under **Lite Edition**, and choose **23.1.1** and **Windows**.
2. Run `QuestaSetup-23.1std.1.993-windows.exe`, select **Questa FPGA Starter Edition**, and finish the installation. Record the installation directory so you can find `vsim.exe` later.

## Request a free Questa license

1. Sign in to the [Altera FPGA Self-Service Licensing Center](https://www.altera.com/sslc) and choose the option to sign up for an evaluation or free license.
2. Select **Questa FPGA Starter Edition (SW-QUESTA)** and click **Next**.
3. Choose an existing computer if its network adapter ID still matches your machine. To add a computer, select **New Computer**, enter a name, set the license type to **FIXED**, and set the computer type to **NIC ID**.
4. In Windows Command Prompt, run `ipconfig /all`. Find the **Physical Address** for your physical Wi-Fi or Ethernet adapter and remove the hyphens. Enter those 12 hexadecimal characters as the **Primary Computer ID**.
5. Click **Generate License**. Save the emailed `.dat` attachment in a permanent folder, such as `C:\intelFPGA_lite\licenses`.

![The evaluation or no-cost license menu in the Self-Service Licensing Center](../quartus/images/license-menu.png)

## Configure and verify the license

1. In Windows Start, search for **Edit the system environment variables**, then click **Environment Variables**.
2. Under **System variables**, add `LM_LICENSE_FILE` with the full path to the downloaded `.dat` file. If the variable already contains a license path, append the new path with a semicolon between entries.
3. Restart Windows, then launch **Questa FPGA Starter Edition** from the Start menu. If Questa reports a licensing error, confirm that the path points to the license file and that the license was issued for your adapter's physical address.
4. If `lmutil` is available, run `lmutil lmdiag` in Command Prompt to check which license is being used.

## Connect Quartus to Questa

If you also want Quartus to launch QuestaSim, complete these steps after [installing Quartus]({% link software/quartus/quartus-installation.md %}).

1. Open Quartus and select **Tools → Options → EDA Tool Options**.
2. In the **QuestaSim** row, browse to the directory containing `vsim.exe`. For the installation shown here, that directory is `C:\intelFPGA_lite\23.1std\questa_fse\win64`.
3. Click **OK** to save the path. For Lab 0, launch Questa independently to run the SystemVerilog testbench.

![Quartus EDA Tool Options with the QuestaSim executable directory configured](../quartus/images/eda-tool-options.png)

Continue with the [functional simulation tutorial]({% link software/questa/questa-tutorial.md %}).

Adapted from the Spring 2026 *Quartus and QuestaSim Installation* handout.
