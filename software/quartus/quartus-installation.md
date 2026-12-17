---
title: Installation
layout: default
parent: Quartus
grand_parent: Software
nav_order: 1
---

# Install Quartus Prime Lite on Windows

Install Quartus Prime Lite 23.1.1 with MAX 10 device support to compile designs and program the DE10-Lite.

1. On the [Quartus Prime Lite 23.1.1 download page for Windows](https://www.altera.com/downloads/fpga-development-tools/quartus-prime-lite-edition-design-software-version-23-1-1-windows){: rel="noreferrer" referrerpolicy="no-referrer" }, select **Individual Files**, then download **Quartus Prime** under **Quartus Software** and **MAX 10 FPGA device support** under **Devices**. Save both files in the same folder.

   You may need to register for an Altera account to download these files.

   If the Altera download page does not open in Firefox, try Google Chrome. We have seen access errors in Firefox.

   <figure style="width: 70%; margin: 1rem 0;">
     <div style="position: relative;">
       <img src="images/quartus-windows-downloads.png" width="1770" height="1143" style="display: block; width: 100%; height: auto;" alt="Altera’s Individual Files tab, with red boxes around the Quartus Prime installer and MAX 10 FPGA device support download rows.">
       <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 21.2% 4.1% 66.2%; border: 3px solid #d00000; pointer-events: none;"></span>
       <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 82% 4.1% 10%; border: 3px solid #d00000; pointer-events: none;"></span>
     </div>
     <figcaption><strong>Figure 1.</strong> Quartus Prime Lite installer and MAX 10 device support downloads on Altera’s Individual Files tab.</figcaption>
   </figure>

2. Run `QuartusLiteSetup-23.1std.1.993-windows.exe` and follow the setup wizard. Leave the default installation directory selected or record the directory you choose.

   <figure style="width: 70%; margin: 1rem 0;">
     <img src="images/quartus-installation-directory.png" width="682" height="539" style="display: block; width: 100%; height: auto;" alt="Quartus installer showing the default installation directory.">
     <figcaption><strong>Figure 2.</strong> Default installation directory in the Quartus setup wizard.</figcaption>
   </figure>

3. On the component selection screen, select **Quartus Prime Lite Edition (Free)** and **MAX 10 FPGA** under **Devices**. Finish the installation.

   <figure style="width: 70%; margin: 1rem 0;">
     <img src="images/quartus-max-10-component-selection.png" width="680" height="540" style="display: block; width: 100%; height: auto;" alt="Quartus installer with MAX 10 FPGA selected under Devices.">
     <figcaption><strong>Figure 3.</strong> MAX 10 FPGA device support selected in the Quartus setup wizard.</figcaption>
   </figure>

Continue with the [Quartus and DE10-Lite tutorial]({% link software/quartus/quartus-tutorial.md %}). For simulation, follow the [QuestaSim installation guide]({% link software/questa/questa-installation.md %}).
