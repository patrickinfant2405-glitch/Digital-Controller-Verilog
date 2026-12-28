# Simulation run and evidence checklist

1. Go to https://www.edaplayground.com/.
2. Choose Verilog/SystemVerilog and Icarus Verilog.
3. Copy `digital_controller.v` into the Design pane.
4. Copy `tb_digital_controller.v` into the Testbench pane.
5. Select Run.
6. Confirm the console ends with `ALL TESTS PASSED`.
7. Open EPWave; add `clk`, `reset`, `enable`, `input_a`, `input_b`, and `output_y`.
8. Capture:
   - Console screenshot showing PASS results and `ALL TESTS PASSED`.
   - Waveform screenshot showing reset, the four test inputs, and registered output.
9. Save screenshots in an `evidence` folder and include them with the submission.

Do not mark validation as passed until the simulator has actually run and the evidence supports it.
