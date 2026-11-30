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

   ![Register for Support Center button in the Siemens customer portal](images/support-portal-register.png){: style="max-width: 70%; height: auto;" }
2. Register with your `@ufl.edu` email address. Enter **University of Florida** as your company and **Student** as your occupation.

   ![Siemens Support Center registration form](images/support-portal-registration.png){: style="max-width: 70%; height: auto;" }
3. Wait for approval from the UF Site Administrator, Dr. Rickard Ewetz. He will approve registration requests at least once per day during the first week of class. After approval, sign in to the [Siemens Support Center](https://support.sw.siemens.com/en-US/). If the downloads are missing, use the support contact in your approval email.

   ![Registration confirmation showing that approval is pending](images/support-portal-registration-pending.png){: style="max-width: 70%; height: auto;" }
4. Open **Questa Simulation**, select release **2026.2**, and download the installer for your operating system. On Windows, choose the 64-bit installer.

   ![Questa Simulation entry in the Siemens Support Center](images/support-portal-questa-simulation.png){: style="max-width: 70%; height: auto;" }

   ![QuestaSim release selection in the Support Center](images/support-portal-latest-release.png){: style="max-width: 70%; height: auto;" }

   ![QuestaSim Windows 64-bit installer in the download list](images/support-portal-windows-64-bit-download.png){: style="max-width: 70%; height: auto;" }

## Install on Windows

1. Run the downloaded executable and choose an installation directory. The default directory is fine.
2. Accept the license agreement and finish the installation.
3. When prompted, add the Questa executable directory to your `PATH` so you can run Questa tools from a terminal. You can also create a desktop shortcut.

   ![QuestaSim installer prompt to create a desktop shortcut](images/installer-desktop-shortcut.png){: style="max-width: 70%; height: auto;" }

   ![QuestaSim installer prompt to add its executable directory to PATH](images/installer-add-questa-to-path.png){: style="max-width: 70%; height: auto;" }

## Configure the UF floating license on Windows

1. In Start, search for **Edit the system environment variables** and open **Environment Variables**.
2. Under **System variables**, create or edit `SALT_LICENSE_SERVER` and set it to `1717@ece-itop-licsvr.ece.ufl.edu`.

   ![Windows environment variable dialog with SALT_LICENSE_SERVER configured](images/questa-license-variable.png){: style="max-width: 70%; height: auto;" }
3. Save the settings and restart Windows.

When working off campus, connect to **GatorLink VPN** before launching QuestaSim.

1. Download and install [Cisco Secure Client from UFIT](https://it.ufl.edu/helpdesk/vpn-clients/). Sign in with your GatorLink account to access the download.
2. Open Cisco Secure Client, connect to `vpn.ufl.edu`, and sign in with your GatorLink credentials.
3. Approve the VPN sign-in in **Duo Mobile**. Stay connected to the VPN while using QuestaSim.

![GatorLink VPN connection in Cisco Secure Client](images/gatorlink-vpn.png){: style="max-width: 70%; height: auto;" }

## Verify the installation

Launch QuestaSim and check that it opens without a license error.

![Successful QuestaSim launch](images/questa-success.png){: style="max-width: 70%; height: auto;" }

To check that the command-line tools are available, open a new terminal and run:

```text
qrun -version
```

If the terminal cannot find `qrun`, check that the Questa executable directory is on your `PATH`. If Questa cannot check out a license, verify the license server setting, restart Windows if you just changed it, and check your connection to the UF network.

![QuestaSim error dialog when a license cannot be checked out](images/questa-license-error.png){: style="max-width: 70%; height: auto;" }

## Simulate the Lab 0 design

Open the [QuestaSim simulation tutorial]({% link software/questa/questa-tutorial.md %}) and follow it with `SimpleLogic.sv` and `SimpleLogic_tb.sv` from the Lab 0 repository.
