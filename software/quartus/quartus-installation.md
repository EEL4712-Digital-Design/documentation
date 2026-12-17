---
title: Installation
layout: default
parent: Quartus
grand_parent: Software
nav_order: 1
---

# Install Quartus Prime Lite on Windows

Install Quartus Prime Lite 23.1.1 with MAX 10 device support to compile designs and program the DE10-Lite.

1. On the [Quartus Prime Lite 23.1.1 download page for Windows](https://www.altera.com/downloads/fpga-development-tools/quartus-prime-lite-edition-design-software-version-23-1-1-windows){: target="_blank" rel="noopener noreferrer" referrerpolicy="no-referrer" }, select **Individual Files**, then download **Quartus Prime** under **Quartus Software** and **MAX 10 FPGA device support** under **Devices**. Save both files in the same folder.

   If the Altera download page does not open in Firefox, try Google Chrome. We have seen access errors in Firefox.

   <figure style="width: 70%; margin: 1rem 0;">
     <div style="position: relative;">
       <img src="images/quartus-windows-downloads.png" width="1770" height="1143" style="display: block; width: 100%; height: auto;" alt="Altera’s Individual Files tab, with red boxes around the Quartus Prime installer and MAX 10 FPGA device support download rows.">
       <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 21.2% 4.1% 66.2%; border: 3px solid #d00000; pointer-events: none;"></span>
       <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 82% 4.1% 10%; border: 3px solid #d00000; pointer-events: none;"></span>
     </div>
     <figcaption><strong>Figure 1.</strong> Quartus Prime Lite installer and MAX 10 device support downloads on Altera’s Individual Files tab.</figcaption>
   </figure>

   Selecting a download link may open the Altera sign-in page. If it appears, enter your email address and select **Next**.

   <figure style="width: 35%; margin: 1rem 0;">
     <img src="images/altera-sign-in.png" width="740" height="583" style="display: block; width: 100%; height: auto;" alt="Altera sign-in page with an email address field and a Next button.">
     <figcaption><strong>Figure 2.</strong> Altera sign-in page.</figcaption>
   </figure>

   You may need to register for an Altera account to download the files. If Altera asks you to complete your profile, fill in the required fields and select **Register**.

   <figure style="width: 70%; margin: 1rem 0;">
     <img src="images/altera-registration-form.png" width="1226" height="1283" style="display: block; width: 100%; height: auto;" alt="Altera registration form with required profile fields and a Register button.">
     <figcaption><strong>Figure 3.</strong> Altera registration form with the email address redacted.</figcaption>
   </figure>

2. Run `QuartusLiteSetup-23.1std.1.993-windows.exe` and follow the setup wizard. Leave the default installation directory selected or record the directory you choose.

   <figure style="width: 35%; margin: 1rem 0;">
     <img src="images/quartus-installation-directory.png" width="682" height="539" style="display: block; width: 100%; height: auto;" alt="Quartus installer showing the default installation directory.">
     <figcaption><strong>Figure 4.</strong> Default installation directory in the Quartus setup wizard.</figcaption>
   </figure>

3. On the component selection screen, select **Quartus Prime Lite Edition (Free)** and **MAX 10 FPGA** under **Devices**. Finish the installation.

   <figure style="width: 35%; margin: 1rem 0;">
     <img src="images/quartus-max-10-component-selection.png" width="680" height="540" style="display: block; width: 100%; height: auto;" alt="Quartus installer with MAX 10 FPGA selected under Devices.">
     <figcaption><strong>Figure 5.</strong> MAX 10 FPGA device support selected in the Quartus setup wizard.</figcaption>
   </figure>

4. When Quartus prompts you to install the USB device drivers, proceed through the **Device Driver Installation Wizard**. When the Altera JTAG driver shows **Ready to use**, click **Finish**. This driver lets Quartus program the DE10-Lite over USB.

   <figure style="width: 50%; margin: 1rem 0;">
     <img src="images/quartus-usb-driver-installation.png" width="503" height="386" style="display: block; width: 100%; height: auto;" alt="Device Driver Installation Wizard showing the Altera JTAG driver ready to use.">
     <figcaption><strong>Figure 6.</strong> Successful installation of the Altera USB driver.</figcaption>
   </figure>

Continue with the [Quartus and DE10-Lite tutorial]({% link software/quartus/quartus-tutorial.md %}). For simulation, follow the [QuestaSim installation guide]({% link software/questa/questa-installation.md %}).
