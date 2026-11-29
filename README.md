# 4-Bit Gray Code Encoder & Decoder in SystemVerilog

[Open the interactive lab](https://thinh-2149.github.io/systemverilog-gray-code/)

input binary_in, gray_in and output gray_out, binary_out are four-bit unsigned words. The circuit is combinational.

## Reproduce

Run from this project directory. Fixtures contain 16 input and expected-output cases.

```sh
iverilog -g2012 -s test -o simulation rtl.sv test.sv
vvp simulation
yosys -p 'read_verilog -sv rtl.sv; synth -top circuit; check -assert; stat'
```

The testbench produces trace.vcd and trace.tsv. Run the simulator first, then run `node build.cjs` and open `dist/index.html` to view the lab with its recorded RTL samples. Opening `lab.html` directly enables the browser model for local use.
