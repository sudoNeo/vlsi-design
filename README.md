# Full Custom and RTL VLSI Design Flow Using Synopsys Toolchain

Designed and verified CMOS building blocks end to end in a 90nm process using a full custom workflow (schematic, simulation, layout, DRC/LVS, extraction, post-layout validation), scaling from basic gates to hierarchical arithmetic.

## Toolchain

* Synopsys Custom Compiler (schematics, symbols, testbenches, layout)
* PrimeSim + PrimeWave (transient, DC sweep, timing, power, frequency)
* IC Validator (DRC, LVS)
* Parasitic extraction and post-layout simulation

## Inverter

Implemented the inverter as the foundation for measurement, layout, and verification workflows.

### Schematic, Symbol, and Testbench

![FIG 1: Inverter Schematic](images/figure1.png)

![FIG 2: Inverter Symbol](images/figure2.png)

![FIG 3: Inverter Test Bench](images/figure3.png)

### Simulation and Measurements

![FIG 4: Transient Analysis Waveform](images/figure4.png)

![FIG 5: DC Sweep Analysis](images/figure5.png)

![FIG 6: Delay Measurement of VOUT and VIN](images/figure6.png)

![FIG 7: Rise and Fall Measurement at 90% and 10% for VOUT](images/figure7.png)

![FIG 8: Average Current Measurement](images/figure8.png)

![FIG 9: Frequency Measurement for VOUT](images/figure9.png)

### Layout and Physical Verification

![FIG 11: Inverter Layout](images/figure11.png)

![FIG 12: DRC Inverter Result](images/figure12.png)

## NAND Gate

Extended the flow to a multi-input CMOS gate and validated behavior against layout implementation.

### Schematic, Symbol, and Testbench

![FIG 13: NAND Schematic](images/figure13.png)

![FIG 14: NAND Symbol](images/figure14.png)

![FIG 15: Test Bench for NAND](images/figure15.png)

### Layout, Verification, and Waveforms

![FIG 16: NAND Layout](images/figure16.png)

![FIG 17: NAND Waveform](images/figure17.png)

![FIG 18: NAND DRC Result](images/figure18.png)

## Ring Oscillator

Built a ring oscillator to study dynamic behavior, frequency, and layout impacts.

### Schematic, Symbol, and Testbench

![FIG 19: Oscillator Schematic](images/figure19.png)

![FIG 20: Oscillator Symbol](images/figure20.png)

![FIG 21: Ring Oscillator Testbench](images/figure21.png)

### Layout, Verification, and Output

![FIG 22: Ring Oscillator Layout](images/figure22.png)

![FIG 23: Ring Oscillator DRC Result](images/figure23.png)

![FIG 24: Ring Oscillator Waveform](images/figure24.png)

## 1-Bit Full Adder (28T)

Implemented a transistor-level full adder and validated correctness through pre and post-layout results.

### Schematic, Symbol, and Testbench

![FIG 25: 1-Bit Full Adder Schematic](images/figure25.png)

![FIG 27: 1-Bit Full Adder Symbol](images/figure27.png)

![FIG 31: 1-Bit Full Adder Testbench](images/figure31.png)

### Layout and Verification

![FIG 26: 1-Bit Full Adder Layout](images/figure26.png)

![FIG 29: 1-Bit Full Adder DRC Results](images/figure29.png)

![FIG 30: 1-Bit Full Adder LVS Results](images/figure30.png)

### Pre and Post-Layout Simulation

![FIG 28: 1-Bit Full Adder Simulation](images/figure28.png)

![FIG 32: 1-Bit Full Adder Post-Layout Simulation](images/figure32.png)

## 4-Bit Ripple Carry Adder (Hierarchical)

Scaled the design using hierarchy to build and verify a full 4-bit ripple carry adder, including post-layout validation.

### Schematic and Layout

![FIG 33: 4-Bit Schematic](images/figure33.png)

![FIG 34: 4-Bit Layout](images/figure34.png)

### Verification

![FIG 35: 4-Bit DRC Results](images/figure35.png)

![FIG 36: 4-Bit LVS Results](images/figure36.png)

### Pre and Post-Layout Simulation

![FIG 37: 4-Bit Simulation](images/figure37.png)

![FIG 38: 4-Bit Post-Layout Simulation](images/figure38.png)

## Skills Demonstrated

* Full custom CMOS design: schematic to layout closure
* PrimeSim characterization: delay, rise/fall, DC sweeps, frequency, average current
* Physical verification: DRC clean and LVS pass with IC Validator
* Extraction-aware validation: post-layout simulation and comparison to schematic results
* Hierarchical digital arithmetic design: from gates to ripple-carry systems
