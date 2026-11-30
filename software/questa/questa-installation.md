---
title: Installation
layout: default
parent: QuestaSim
grand_parent: Software
nav_order: 1
---

# Install QuestaSim

Use Siemens QuestaSim 2026.2 to compile and simulate SystemVerilog designs for EEL 4712.

## Get access to the installer

1. Open the [Siemens customer portal](https://customer.sw.siemens.com/en-US) and choose **Register for Support Center**.

   ![Register for Support Center button in the Siemens customer portal](images/support-portal-register.png)
2. Register with your `@ufl.edu` email address. Enter **University of Florida** as your company and **Student** as your occupation.

   ![Siemens Support Center registration form](images/support-portal-registration.png)
3. Wait for approval from the UF site administrator. After approval, sign in to the [Siemens Support Center](https://support.sw.siemens.com/en-US/). If the downloads are missing, use the support contact in your approval email.

   ![Registration confirmation showing that approval is pending](images/support-portal-registration-pending.png)
4. Open **Questa Simulation**, select release **2026.2**, and download the installer for your operating system. On Windows, choose the 64-bit installer.

   ![Questa Simulation entry in the Siemens Support Center](images/support-portal-questa-simulation.png)

   ![QuestaSim release selection in the Support Center](images/support-portal-latest-release.png)

   ![QuestaSim Windows 64-bit installer in the download list](images/support-portal-windows-64-bit-download.png)

## Install on Windows

1. Run the downloaded executable and choose an installation directory. The default directory is fine.
2. Accept the license agreement and finish the installation.
3. When prompted, add the Questa executable directory to your `PATH` so you can run Questa tools from a terminal. You can also create a desktop shortcut.

   ![QuestaSim installer prompt to create a desktop shortcut](images/installer-desktop-shortcut.png)

   ![QuestaSim installer prompt to add its executable directory to PATH](images/installer-add-questa-to-path.png)

## Configure the UF floating license on Windows

1. In Start, search for **Edit the system environment variables** and open **Environment Variables**.
2. Under **System variables**, create or edit `SALT_LICENSE_SERVER` and set it to `1717@ece-itop-licsvr.ece.ufl.edu`.

   ![Windows environment variable dialog with SALT_LICENSE_SERVER configured](images/questa-license-variable.png)
3. Save the settings and restart Windows.

When working off campus, connect to **GatorLink VPN** in Cisco Secure Client before launching QuestaSim. Sign in with your GatorLink credentials, approve the Duo prompt if requested, and stay connected while using the simulator.

![GatorLink VPN connection in Cisco Secure Client](images/gatorlink-vpn.png)

## Verify the installation

Launch QuestaSim and check that it opens without a license error.

![Successful QuestaSim launch](images/questa-success.png)

To check that the command-line tools are available, open a new terminal and run:

```text
qrun -version
```

If the terminal cannot find `qrun`, check that the Questa executable directory is on your `PATH`. If Questa cannot check out a license, verify the license server setting, restart Windows if you just changed it, and check your connection to the UF network.

![QuestaSim error dialog when a license cannot be checked out](images/questa-license-error.png)

## Connect Quartus to Questa

If you want Quartus to launch QuestaSim, open **Tools → Options → EDA Tool Options** in Quartus. In the **QuestaSim** row, select the directory containing `vsim.exe` in your Siemens installation and click **OK**.

## Simulate the Lab 0 design

Open the [QuestaSim simulation tutorial]({% link software/questa/questa-tutorial.md %}) and follow it with `SimpleLogic.sv` and `SimpleLogic_tb.sv` from the Lab 0 repository.

Adapted from the [EEL 5721 QuestaSim installation guide](https://eel5721-reconfigurable-computing.github.io/documentation/software/questa/questa-installation.html).
