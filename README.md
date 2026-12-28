# Digital Controller - Task 02: Write Verilog

## Deliverables
- `digital_controller.v`: synthesizable RTL design.
- `tb_digital_controller.v`: self-checking Verilog testbench.
- `truth_table.csv`: complete 16-row binary truth table.
- `validation_results.csv`: planned validation cases and evidence to capture.
- `assumptions_and_decisions.md`: design assumptions, decisions, limitations and workflow.
- `simulation_run_instructions.md`: exact EDA Playground setup and evidence instructions.

## Function
The controller implements the Boolean condition:

    output_y(next) = 0                         when reset = 1
    output_y(next) = enable & input_a & input_b when reset = 0

The output is a register updated on the rising edge of `clk`. Reset is active-high and synchronous.

## Run in EDA Playground
1. Open https://www.edaplayground.com/
2. Select **Verilog/SystemVerilog** as the language and **Icarus Verilog 12.0** (or another available Icarus version) as simulator.
3. Paste `digital_controller.v` in the Design pane.
4. Paste `tb_digital_controller.v` in the Testbench pane.
5. Enable **Open EPWave after run** if available.
6. Click **Run**. The console should show PASS lines and `ALL TESTS PASSED`.
7. Open EPWave and capture a readable screenshot showing `clk`, `reset`, `enable`, `input_a`, `input_b`, and `output_y`.
8. Save the console output and waveform screenshot beside this README for submission.

## Validation status
The RTL and self-checking testbench are prepared. This package has not been executed by an installed Verilog simulator in this workspace. Therefore no RTL simulation pass is claimed here. Run the testbench using the steps above and attach the actual console and waveform evidence before submitting.
