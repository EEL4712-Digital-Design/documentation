---
title: DE10-Lite Tutorial
layout: default
parent: Quartus
grand_parent: Software
nav_order: 2
---

# Compile and Program the DE10-Lite with Quartus

In this tutorial, you’ll learn how to map the SystemVerilog design you simulated in QuestaSim onto the DE10-Lite FPGA board. You’ll assign the design’s signals to board pins, compile the design in Quartus, and program the FPGA.

Before starting, [get the tutorial files]({% link lab0-files.md %}), [install Quartus Prime Lite with MAX 10 device support]({% link software/quartus/quartus-installation.md %}), and complete the [QuestaSim simulation tutorial]({% link software/questa/questa-tutorial.md %}).

## Create the project

<p><mark style="background-color: #ff0; color: #000;"><strong>Do not use spaces anywhere in the full Quartus project path. This includes every parent folder and the project folder itself. Use only letters, numbers, and underscores in folder names.</strong></mark></p>

1. Use [SimpleLogic.sv](https://github.com/EEL4712-Digital-Design/lab0-main/blob/main/SimpleLogic.sv) and [top_level.sv](https://github.com/EEL4712-Digital-Design/lab0-main/blob/main/top_level.sv) from your Lab 0 repository. Keep them in a lab folder such as `C:\Digital_Design\Lab0`. The `top_level.sv` wrapper gives the DE10-Lite switch and LED pins descriptive port names, connecting `sw[0]` through `sw[3]` to the `SimpleLogic` inputs `A` through `D`, respectively, and routing output `Z` to `leds[0]`. [Figure 1](#lab0-signal-paths) shows these connections.

   <figure id="lab0-signal-paths">
     <img src="images/lab0-switch-led-mapping.png" alt="Four slide switches, SW0 through SW3, connect through sw[0] through sw[3] to inputs A, B, C, and D, respectively. Output Z connects through leds[0] to the red LED labeled LEDR0.">
     <figcaption><strong>Figure 1.</strong> Signal paths between the DE10-Lite switches and LED, top_level.sv, and SimpleLogic.sv.</figcaption>
   </figure>

   In `top_level.sv`, the declaration `SimpleLogic circuit (...)` creates one instance of the `SimpleLogic` module and names it `circuit`. The arrows point to the module type and the instance name.

   <figure>
     <img src="images/lab0-top-level-annotated.png" width="1520" height="876" alt="The original top_level.sv source with red arrows labeling the SimpleLogic module type, the circuit instance, the switch inputs A through D, and the output Z that drives leds[0].">
     <figcaption>How top_level.sv instantiates and connects SimpleLogic.</figcaption>
   </figure>

   In a named port connection such as `.A(sw[0])`, the name after the dot is a port on `SimpleLogic`, and the expression in parentheses is the signal in `top_level` connected to that port.

2. Open Quartus Prime Lite and select **File → New Project Wizard**. Use the lab folder as the working directory, `Lab0` as the project name, and `top_level` as the top-level entity.

   <figure style="width: 70%; margin: 1rem 0;">
     <img src="images/quartus-project-directory.png" style="display: block; width: 100%; height: auto;" alt="Quartus New Project Wizard showing the Lab0 project and top_level entity">
     <figcaption><strong>Figure 2.</strong> Set the project directory, project name, and top-level entity.</figcaption>
   </figure>

3. Select **Empty project**. On **Add Files**, add `SimpleLogic.sv` and `top_level.sv`. If you need to set the file type manually, choose **SystemVerilog HDL File** for both files. To add them later, use **Project → Add/Remove Files in Project**.

   <figure>
     <img src="images/quartus-add-systemverilog-files.png" alt="Quartus Add Files page listing top_level.sv and SimpleLogic.sv as SystemVerilog HDL File">
     <figcaption><strong>Figure 3.</strong> Add both source files as SystemVerilog HDL files.</figcaption>
   </figure>

4. On **Family, Device & Board Settings**, open the **Board** tab, select **MAX 10 DE10 - Lite**, and clear **Create top-level design file**. The supplied wrapper connects the design to the board's switches and LEDs.

<figure style="width: 60%; margin: 1rem 0;">
  <div style="position: relative;">
    <img src="images/board-selection.png" width="792" height="645" style="display: block; width: 100%; height: auto;" alt="MAX 10 DE10-Lite board settings with Create top-level design file unchecked">
    <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 78.8% 75% 17.2% 2.4%; border: 3px solid #d00000; pointer-events: none;"></span>
  </div>
  <figcaption><strong>Figure 4.</strong> Select the MAX 10 DE10-Lite board and leave Create top-level design file unchecked.</figcaption>
</figure>

## Set up the EDA simulation tool

1. If Quartus does not know where QuestaSim is installed, open **Tools → Options → EDA Tool Options** in Quartus. In the **QuestaSim** row, select the directory containing `vsim.exe` and click **OK**.
2. On the wizard’s **EDA Tool Settings** page, find the **Simulation** row. Select **QuestaSim** for **Tool Name** and **SystemVerilog HDL** for **Format(s)**. This setting controls the Quartus-generated simulation output. Keep your design and testbench files as `.sv`.
3. Leave **Run gate-level simulation automatically after compilation** unchecked. Click **Next**, review the summary, and click **Finish**. Run the Lab 0 functional simulation separately in QuestaSim.

For an existing project, open **Assignments → Settings → EDA Tool Settings → Simulation** to update the tool and format.

<figure style="width: 50%; margin: 1rem 0;">
  <div style="position: relative;">
    <img src="images/eda-simulation-settings.png" width="804" height="656" style="display: block; width: 100%; height: auto;" alt="Quartus EDA Tool Settings with QuestaSim and SystemVerilog HDL boxed in red in the Simulation row">
    <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 29.4% 47.3% 66.2% 17.8%; border: 3px solid #d00000; pointer-events: none;"></span>
  </div>
  <figcaption><strong>Figure 5.</strong> Select QuestaSim and SystemVerilog HDL in the Simulation row.</figcaption>
</figure>

## Compile the design

1. In the **Project Navigator**, select **Files**. Right-click `top_level.sv` and choose **Set as Top-Level Entity**.

   <figure>
     <div style="position: relative;">
       <img src="images/quartus-set-top-level-entity.png" width="1129" height="748" style="display: block; width: 100%; height: auto;" alt="Quartus Project Navigator in Files view with the Set as Top-Level Entity command outlined in red">
       <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 29.8% 67% 66.4% 5.7%; border: 3px solid #d00000; pointer-events: none;"></span>
     </div>
     <figcaption><strong>Figure 6.</strong> Set top_level.sv as the top-level entity before compiling.</figcaption>
   </figure>

2. Select **Processing → Start Compilation**.
3. Review **Compilation Report → Flow Summary** and the Messages pane. Resolve errors and investigate warnings about the top-level entity, pin assignments, or electrical settings before programming.

   <figure>
     <div style="position: relative;">
       <img src="images/quartus-lab0-compile-design.png" width="1380" height="752" style="display: block; width: 100%; height: auto;" alt="Quartus Flow Summary showing a successful compilation, with the Processing menu and Compile Design task outlined in red">
       <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 4.3% 76.8% 92.5% 18.1%; border: 3px solid #d00000; pointer-events: none;"></span>
       <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 43.3% 87.2% 53.7% 4.5%; border: 3px solid #d00000; pointer-events: none;"></span>
     </div>
     <figcaption><strong>Figure 7.</strong> Successful Lab 0 compilation in the Quartus Flow Summary.</figcaption>
   </figure>

## View the design in RTL Viewer

1. After the first successful compilation, open **Tools → Netlist Viewers → RTL Viewer**, or select **RTL Viewer** under **Netlist Viewers** in the **Tasks** pane. The viewer shows a schematic of the design structure before Quartus maps it to FPGA resources.
2. In the schematic, find the `circuit` instance of `SimpleLogic`. Trace `sw[3:0]` to its inputs and follow its output `Z` to `leds[0]`.
3. Click the **+** in the upper-left corner of the `SimpleLogic:circuit` block to expand it and view the gates that drive `Z`.

   <div style="display: flex; flex-wrap: wrap; gap: 1rem; margin: 1rem 0;">
     <figure style="flex: 1 1 260px; min-width: 0; margin: 0;">
       <div style="position: relative;">
         <img src="images/quartus-rtl-viewer.png" width="1379" height="747" style="display: block; width: 100%; height: auto;" alt="Quartus with RTL Viewer outlined in red in the Tasks pane and the SimpleLogic instance connected to the switch inputs and LED output">
         <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 67.2% 84% 29.3% 8.5%; border: 3px solid #d00000; pointer-events: none;"></span>
       </div>
       <figcaption><strong>Figure 8a.</strong> RTL Viewer in the Tasks pane and the top-level Lab 0 schematic.</figcaption>
     </figure>
     <figure style="flex: 1 1 260px; min-width: 0; margin: 0;">
       <img src="images/quartus-rtl-viewer-simplelogic.png" width="921" height="635" style="display: block; width: 100%; height: auto; aspect-ratio: 1379 / 747; object-fit: cover; object-position: top;" alt="Quartus RTL Viewer showing the expanded SimpleLogic circuit and the gates that drive Z">
       <figcaption><strong>Figure 8b.</strong> Gate schematic inside the expanded SimpleLogic block.</figcaption>
     </figure>
   </div>

## Assign the board pins

Quartus can route a design’s inputs and outputs to many FPGA pins. On the DE10-Lite, the board’s wiring determines which physical pin connects to each switch or LED. Pin Planner tells Quartus which of those physical pins to connect to each port in your design. For example, routing `sw[0]` to SW0 lets that switch drive input `A` through `top_level.sv`.

1. Open **Assignments → Pin Planner** after the first compile. Drag the divider upward if you need more room for the table. Find the `sw[0]` through `sw[3]` and `leds[0]` rows under **Node Name**. Their **Location** cells are initially blank. **Fitter Location** may already show pins chosen by Quartus during compilation.

   <figure>
     <div style="position: relative;">
       <img src="images/quartus-lab0-pin-locations.png" width="1106" height="861" style="display: block; width: 100%; height: auto;" alt="Quartus Pin Planner with a red box around the blank Location cells for leds[0] and sw[3] through sw[0]">
       <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 69.9% 63.3% 18.9% 27.5%; border: 3px solid #d00000; pointer-events: none;"></span>
     </div>
     <figcaption><strong>Figure 9a.</strong> Pin Planner before assignment. The five boxed Location cells are blank.</figcaption>
   </figure>

2. Find the board’s pin locations with either of these methods.

   - Look up SW0–SW3 in Table 3-4 on printed page 26 and LEDR0 in Table 3-5 on printed page 27 of the [Terasic DE10-Lite User Manual](https://github.com/EEL4712-Digital-Design/lab0-main/blob/main/DE10-Lite_User_Manual.pdf) included with Lab 0.
   - If you have the DE10-Lite board reference project, search its Quartus settings file (`.qsf`) for the location assignments for the same switch and LED signals.

3. Compare the pins you found with the expected Lab 0 assignments.

   | Board signal | Node Name | Location | I/O Standard |
   | --- | --- | --- | --- |
   | SW0 | `sw[0]` | `PIN_C10` | 3.3-V LVTTL |
   | SW1 | `sw[1]` | `PIN_C11` | 3.3-V LVTTL |
   | SW2 | `sw[2]` | `PIN_D12` | 3.3-V LVTTL |
   | SW3 | `sw[3]` | `PIN_C12` | 3.3-V LVTTL |
   | LEDR0 | `leds[0]` | `PIN_A8` | 3.3-V LVTTL |

4. In Pin Planner, enter each pin in the corresponding **Location** cell. You can type the pin name or open the drop-down and scroll to it. Set **I/O Standard** to **3.3-V LVTTL** for all five rows. Recompile before programming and verify that **Fitter Location** matches **Location** for each signal.

   If Quartus reports that a pin is already assigned, find the other row with that pin in the **Location** column. Clear the previous assignment from that row, then assign the pin to the intended Lab 0 signal.

   When the pin locations are complete, the five **Location** and **Fitter Location** entries should match [Figure 9b](#lab0-pin-locations-complete). The screenshot shows **2.5 V** in the **I/O Standard** column. Use **3.3-V LVTTL** as specified in the table above.

   <figure id="lab0-pin-locations-complete">
     <div style="position: relative;">
       <img src="images/quartus-lab0-pin-locations-complete.png" width="1109" height="860" style="display: block; width: 100%; height: auto;" alt="Pin Planner with a red outline around the node names and assigned pin locations for leds[0] and sw[0] through sw[3]">
       <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 70.2% 63.2% 18.6% 5.1%; border: 3px solid #d00000; pointer-events: none;"></span>
     </div>
     <figcaption><strong>Figure 9b.</strong> Completed Lab 0 pin locations in Pin Planner.</figcaption>
   </figure>

### Reuse pin assignments in another lab

1. In **Pin Planner**, select **File → Export** and save the assignments as `pin_assignments.tcl` in a folder shared by your lab projects.
2. In the new Quartus project, open **Tools → Tcl Scripts → Add to Project** and select the saved script.
3. Select the script and click **Run**. Open **Pin Planner** to verify that the imported assignments match the active top-level ports. A name mismatch can leave a port without its intended pin.

<figure>
  <img src="images/tools-tcl-scripts.png" alt="Quartus Tools menu with Tcl Scripts highlighted">
  <figcaption><strong>Figure 10.</strong> Open Tcl Scripts from the Tools menu.</figcaption>
</figure>

<figure>
  <img src="images/tcl-scripts.png" alt="Quartus Tcl Scripts dialog with the Add to Project and Run controls">
  <figcaption><strong>Figure 11.</strong> Add the pin assignment script to the project and run it.</figcaption>
</figure>

<figure>
  <img src="images/tcl-script-executed.png" alt="Quartus confirmation dialog reporting that the Tcl script executed">
  <figcaption><strong>Figure 12.</strong> Quartus confirms that the Tcl script ran.</figcaption>
</figure>

*After Quartus confirms that your script ran, check the imported assignments in Pin Planner.*

## Program the DE10-Lite

1. Verify all five Lab 0 pin assignments in Pin Planner. Go to **Assignments → Device → Device and Pin Options → Unused Pins**, select **As input tri-stated**, and click **OK**. Run **Processing → Start Compilation** again so `Lab0.sof` includes the final pin assignments and unused-pin setting.
2. Power the DE10-Lite and connect its USB-Blaster port to your computer. If the board is running the factory diagnostic, its seven-segment displays count repeatedly from `0` through `F`. If a board expected to run the factory diagnostic does not show this pattern, ask your TA before programming.

   Open **Tools → Programmer** in Quartus. You can also click the **Programmer** toolbar icon or select **Program Device (Open Programmer)** in the Tasks pane.

   <figure>
     <div style="position: relative;">
       <img src="images/quartus-lab0-open-programmer.png" width="1381" height="750" style="display: block; width: 100%; height: auto;" alt="Quartus with Programmer selected in the Tools menu and the Programmer toolbar icon outlined in red">
       <span aria-hidden="true" style="position: absolute; box-sizing: border-box; inset: 9.1% 44.5% 87% 53.6%; border: 3px solid #d00000; pointer-events: none;"></span>
     </div>
     <figcaption><strong>Figure 13.</strong> Open Programmer from the Tools menu or the toolbar.</figcaption>
   </figure>

3. Click **Hardware Setup**, select **USB-Blaster [USB-x]**, and use **JTAG** mode. If USB-Blaster is missing, check the USB connection and install the driver from the Quartus installation directory. [Altera USB-Blaster driver instructions](https://docs.altera.com/r/docs/683076/current/altera-fpga-download-cable-user-guide/installing-the-altera-fpga-download-cable-driver-on-windows)
4. Use `output_files/Lab0.sof` for volatile JTAG programming. If the file is missing from the list, click **Add File** and select it. Check **Program/Configure**, click **Start**, and wait for progress to reach **100%**. A `.pof` targets nonvolatile configuration memory and can replace the factory design.
5. Test the design using the [expected values from the QuestaSim tutorial]({% link software/questa/questa-tutorial.md %}#understanding-the-testbench). LEDR0 is active-high, so it turns on when `Z = 1` and off when `Z = 0`. Start with SW0–SW3 down, then raise SW0, SW1, SW2, and SW3 in order, leaving each switch up. LEDR0 should be on, off, on, off, then on.

<figure>
  <img src="images/programmer.png" alt="Quartus Programmer with USB-Blaster, JTAG mode, Lab0.sof, and Program/Configure selected">
  <figcaption><strong>Figure 14.</strong> Programmer with USB-Blaster, JTAG mode, and Lab0.sof selected.</figcaption>
</figure>
