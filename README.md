# VHDL designs for digital logic and signal processing

Course exercises in VHDL, from basic combinational logic to fixed-point filters, FFT-based correlation and pulse frequency estimation. The projects were made with Xilinx ISE 14.7. Most target a Spartan-6 (XC6SLX9); folder 018 targets a Virtex-6.

## Authorship

All designs in this repository are exercises from a VHDL course.

- **Written by me while following the course:** 000, 001, 003 to 006, 019 to 021 and `SPI_Protocol`.
- **TO CONFIRM BEFORE MERGING:** whether 002, 007 to 018, `Simple_Algorithm` and `SysGen_Example` are my own code or project files supplied with the course.
- **TO CONFIRM BEFORE MERGING:** course name and teacher to credit.

Files in the `ipcore_dir` folders and the generated files in `SysGen_Example` come from Xilinx tools and remain under Xilinx's terms.

## Selected designs

### [4-point FFT](006_FFT_4_Point)

A radix-2 FFT for complex input, built from four instances of one butterfly block.

- 16-bit signed real and imaginary inputs, 17-bit outputs, all four points in parallel
- Two register stages, accepting a new set of four points every clock cycle
- No multipliers: the only non-trivial twiddle factor, −j, is done by swapping the real and imaginary parts and changing one sign
- Inputs need one bit of headroom (−16384 to 16383), because the first-stage results are reduced to 16 bits

### [Complex multiplier](005_Complex_Multiplication)

Multiplies an 18-bit complex number by a 14-bit complex number and gives a 32-bit result.

- Three register stages (inputs, products, sums), accepting a new pair every clock cycle
- Four real multiplications, with real part `ArBr − AiBi` and imaginary part `AiBr + ArBi`

## All designs

### Digital logic

| Folder | Design |
| --- | --- |
| [000_full_adder](000_full_adder) | 1-bit full adder and 4-bit ripple-carry adders built from it |
| [001_signed_adder](001_signed_adder) | 16-bit signed adder with carry in and carry out |
| [002_Pipeline_Adder](002_Pipeline_Adder) | 31-bit unsigned adder, split into two halves and pipelined |
| [003_Decoder_2x4_in_Process](003_Decoder_2x4_in_Process) | 2-to-4 decoder with enable |
| [004_Multiplexer_4X1](004_Multiplexer_4X1) | 4-to-1 multiplexer with enable |
| [020_Randoom_Number_LFSR_algorithm](020_Randoom_Number_LFSR_algorithm) | 50-bit LFSR pseudo-random generator with loadable seed, start and stop |
| [021_Sequence_Detector](021_Sequence_Detector) | Detector for a 5-bit serial pattern, set by a generic |
| [SPI_Protocol](SPI_Protocol) | Write-only serial (SPI-style) transmitter for programming a DDS chip: 8-bit address, then up to 64 data bits depending on the register |

### Signal processing

| Folder | Design |
| --- | --- |
| [005_Complex_Multiplication](005_Complex_Multiplication) | Pipelined complex multiplier |
| [006_FFT_4_Point](006_FFT_4_Point) | 4-point FFT |
| [007_AM_Modulation](007_AM_Modulation) | Amplitude modulation using two Xilinx DDS cores |
| [008_FIR_Filter_Direct_Form](008_FIR_Filter_Direct_Form) | 4-tap FIR filter, direct form |
| [009_FIR_Filter_Direct_Form_Pipeline_1](009_FIR_Filter_Direct_Form_Pipeline_1) | The same FIR filter with registered products and an adder tree |
| [010_FIR_Filter_Direct_Form_Pipeline_2](010_FIR_Filter_Direct_Form_Pipeline_2) | The same FIR filter as a multiply-accumulate chain with matching input delays |
| [011_FIR_Filter_Direct_Form_Symmetry](011_FIR_Filter_Direct_Form_Symmetry) | The same FIR filter using coefficient symmetry: two multiplications instead of four |
| [012_IIR_Filter_Transposed_Direct_Form_II](012_IIR_Filter_Transposed_Direct_Form_II) | 4th-order IIR filter, transposed direct form II, plus a version with ChipScope debug cores |
| [013_IIR_Filter_Transposed_Direct_Form_II_Pipeline](013_IIR_Filter_Transposed_Direct_Form_II_Pipeline) | The same IIR filter with registered feed-forward products |
| [014_IIR_Filter_Transposed_Direct_Form_II_Saturated](014_IIR_Filter_Transposed_Direct_Form_II_Saturated) | The same IIR filter with a saturated 14-bit output |
| [015_IIR_Filter_Transposed_Direct_Form_II_Series](015_IIR_Filter_Transposed_Direct_Form_II_Series) | IIR filter built from two second-order sections (biquads) in series |
| [016_Frequency_Domain_Correlation](016_Frequency_Domain_Correlation) | 128-point correlation: two FFTs, conjugate multiplication, inverse FFT (Xilinx FFT cores) |
| [017_Moving_Average_Filter](017_Moving_Average_Filter) | 4-sample moving average using a running sum |
| [018_Pulse_Frequency_Estimation](018_Pulse_Frequency_Estimation) | Pulse frequency estimation: I/Q demodulation, threshold detection, 128-point FFT, peak search and interpolation between bins |
| [019_IIR_Filter_low_pass](019_IIR_Filter_low_pass) | The same filter code as 013, in a separate project |
| [Simple_Algorithm](Simple_Algorithm) | Adds a scaled 2 MHz sine from a Xilinx DDS core to an input signal |

### Tool example

| Folder | Design |
| --- | --- |
| [SysGen_Example](SysGen_Example) | Up/down counter generated with Xilinx System Generator and used from VHDL |

## Using the projects

1. Open the `.xise` file in a design's folder with Xilinx ISE 14.7.
2. If the folder has a testbench (`*_tb.vhd` or `*TestBench.vhd`), run it in ISim.

- Folders 003, 005, 006, 019, 020 and `SPI_Protocol` have no testbench yet.
- The testbenches in 007 to 018 and `Simple_Algorithm` read or write text files at fixed Windows paths such as `\Examples\...`. Change these paths to match your computer first.
- Folders 007 to 018 and `Simple_Algorithm` also contain a Simulink model. In most of them, a MATLAB script (`Compare.m`) plots the model output against the VHDL simulation.
