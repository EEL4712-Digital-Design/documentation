---
title: Advanced Use
layout: default
parent: QuestaSim
grand_parent: Software
nav_order: 3
---

# Advanced QuestaSim Use

- [Change how a signal value is displayed](#change-how-a-signal-value-is-displayed)
- [Launch a simulation from the command line](#launch-a-simulation-from-the-command-line)
- [Override a testbench parameter](#override-a-testbench-parameter)
- [View signals in the design hierarchy](#view-signals-in-the-design-hierarchy)
- [Simulate Quartus IP in QuestaSim](#simulate-quartus-ip-in-questasim)

## Change how a signal value is displayed

1. In the **Wave** window, right-click the name of the signal whose values you want to reformat.
2. Open **Radix** and choose **Binary**, **Hexadecimal**, **Decimal** for signed values, or **Unsigned** for unsigned decimal values. Choose **Use Global Setting** to return the signal to the default display format.

Changing the radix only affects how QuestaSim displays the value. The signal’s bits stay the same. For example, `4'b1111` displays as `-1` in **Decimal**, `15` in **Unsigned**, and `F` in **Hexadecimal**.

<figure>
  <img src="images/questa-wave-signal-radix.png" alt="QuestaSim Wave window with the signal context menu open and Decimal highlighted in the Radix submenu">
  <figcaption><strong>Figure 1.</strong> Choose a signal’s display radix in the Wave window.</figcaption>
</figure>

## Launch a simulation from the command line

Compile your design and testbench first. From the project directory where the compiled `work` library is mapped, launch QuestaSim from your system terminal. This example uses the Lab 2 adder testbench.

```bash
vsim -gui -voptargs=+acc work.adder_tb
```

If QuestaSim is already open, enter the command in its **Transcript** without `-gui`.

```tcl
vsim -voptargs=+acc work.adder_tb
```

`-voptargs=+acc` preserves signals during optimization so you can add them to the Wave window. The command loads the testbench at time zero. Add the signals you want to inspect, then enter `run -all` in the Transcript to run the testbench. The [functional simulation tutorial]({% link software/questa/questa-tutorial.md %}#display-the-signals) shows how to add signals to the Wave window.

## Override a testbench parameter

The Lab 2 testbench `adder_tb` defaults to `WIDTH = 8` and passes that parameter to its signed and unsigned adder instances. To test at width 4, set `WIDTH` when you load the testbench.

### Using the Start Simulation dialog

1. Select **Simulate → Start Simulation**. On the **Design** tab, expand `work` and select `adder_tb`.
2. Open **Others**. Under **Generics/Parameters**, click **Add**. Enter `WIDTH` for **Name** and `4` for **Value**. Leave **Override Instance-specific Values** unchecked.

   <figure>
     <img src="images/questa-parameter-override.png" alt="QuestaSim Start Simulation dialog on the Others tab, with WIDTH set to 4 under Generics/Parameters and Override set to no">
     <figcaption><strong>Figure 2.</strong> Override WIDTH in the Start Simulation dialog.</figcaption>
   </figure>

3. Click **OK** to load the testbench, then select **Simulate → Run → Run -All**.

### Using the Transcript

```tcl
vsim -voptargs=+acc -gWIDTH=4 work.adder_tb
run -all
```

You can also add `-gWIDTH=4` to the terminal launch command above. To try another width, end the current simulation and reload the testbench with the new value. To use the default width, omit the override.

## View signals in the design hierarchy

1. Load the testbench with signal visibility enabled. In the **Structure** pane (often labeled **sim**), expand the testbench to see its instantiated modules. For example, expand `adder_tb` and select `dut_signed` to inspect the signed adder instance.

   <figure>
     <div style="border: 2px dashed #888; padding: 2rem; text-align: center;">Screenshot TBD</div>
     <figcaption><strong style="color: #c62828;">TBD: Show the expanded testbench hierarchy with dut_signed selected.</strong></figcaption>
   </figure>

2. Select the signals in the **Objects** pane and drag them into the **Wave** pane. Select a different instance in **Structure** to see that instance’s signals in **Objects**. From the Transcript, you can also add signals under one instance recursively.

   ```tcl
   add wave -r sim:/adder_tb/dut_signed/*
   ```

3. Run the simulation. If you already ran it before adding signals, restart it and run again to capture them from time zero.

   <figure>
     <div style="border: 2px dashed #888; padding: 2rem; text-align: center;">Screenshot TBD</div>
     <figcaption><strong style="color: #c62828;">TBD: Show the instance’s signals in Objects and the resulting traces in Wave.</strong></figcaption>
   </figure>

## Simulate Quartus IP in QuestaSim

Quartus-generated IP, such as a ROM or FIFO, may depend on simulation models and device libraries. Generate the IP’s simulation files before compiling the testbench.

1. Open the IP in Quartus and generate its functional simulation model and QuestaSim setup files, where available. For a Platform Designer system, enable simulation output when generating the system.
2. If Quartus generates `msim_setup.tcl`, follow the template inside it. Set `QSYS_SIMDIR` to the generated simulation directory if the script requires it, use the script’s compile commands to load the IP models and libraries, and compile your own RTL and testbench into `work`. For a setup script that provides `com`, that command compiles the generated IP RTL. [Quartus Prime Standard Edition simulation guide](https://docs.altera.com/r/docs/683080/23.1/intel-quartus-prime-standard-edition-user-guide-third-party-simulation/sourcing-questasim-simulator-setup-scripts)
3. Set `TOP_LEVEL_NAME` to the testbench module name and use the script’s elaboration command. If it provides `elab_debug`, use it to preserve waveform visibility. Make sure memory initialization files, such as `.mif` or `.hex` files, are where the model expects them. Add the signals you want to inspect, then enter `run -all`. [Altera’s generated script command reference](https://docs.altera.com/r/docs/730191/25.3/questa-edition-simulation-user-guide/commands-defined-in-msim_setup.tcl)

   <figure>
     <div style="border: 2px dashed #888; padding: 2rem; text-align: center;">Screenshot TBD</div>
     <figcaption><strong style="color: #c62828;">TBD: Show a Quartus IP testbench loaded in QuestaSim with the IP signals in the Wave window.</strong></figcaption>
   </figure>
