<h1 align="left">E Abijay</h1>

<p align="left">
  <b>Electronics &amp; Communication Engineering</b> &nbsp;·&nbsp; VLSI &nbsp;·&nbsp; Digital Design &nbsp;·&nbsp; Embedded Systems<br>
  I build digital hardware and wireless systems, from transistors up to firmware, and I like to verify what I build.
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Based_in-India-0b1f2a?style=flat-square&labelColor=0b1f2a&color=1d4e63" alt="India">
  <img src="https://img.shields.io/badge/Focus-VLSI_%C2%B7_Embedded_%C2%B7_Comms-0b1f2a?style=flat-square&labelColor=0b1f2a&color=1d4e63" alt="Focus">
  <img src="https://img.shields.io/badge/Open_to-Internships_%26_Collabs-0b1f2a?style=flat-square&labelColor=0b1f2a&color=2a9d8f" alt="Open to">
  <a href="https://github.com/EAbijay7?tab=repositories"><img src="https://img.shields.io/badge/Repos-6-0b1f2a?style=flat-square&labelColor=0b1f2a&color=1d4e63" alt="Repos"></a>
</p>

```verilog
// my workflow, as hardware
module abijay (
    input  wire       clk,
    output reg  [1:0] stage      // 0: build  1: simulate  2: verify  3: understand
);
    initial stage = 2'd0;
    always @(posedge clk) stage <= stage + 2'd1;   // wraps around, forever
endmodule
```

<br>

## What I work on

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>Digital design &amp; VLSI</h4>
      RTL design, arithmetic circuits, and transistor-level implementation in Cadence Virtuoso.
    </td>
    <td width="33%" valign="top">
      <h4>Embedded systems</h4>
      Sensor-driven prototypes on ESP32, Arduino and 8051, built around real hardware constraints.
    </td>
    <td width="33%" valign="top">
      <h4>Wireless &amp; signals</h4>
      LoRa and frequency hopping, plus optical, acoustic and RF link modelling, and event-driven DSP.
    </td>
  </tr>
</table>

<br>

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/EAbijay7/4x4-modified-booth-multiplier">4×4 Modified Booth Multiplier</a></h3>
      <p>Transistor-level signed multiplier designed in <b>Cadence Virtuoso</b> on the <b>GPDK90</b> process.</p>
      <sub><code>Cadence</code> &nbsp; <code>GPDK90</code> &nbsp; <code>VLSI</code></sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/EAbijay7/smart-elder-safety-fall-detection-esp32">Smart Elder Safety System</a></h3>
      <p>ESP32 safety monitor using <b>multi-sensor fusion</b> for fall detection, inactivity and environment monitoring, with emergency alerts.</p>
      <sub><code>C++</code> &nbsp; <code>ESP32</code> &nbsp; <code>Sensor fusion</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/EAbijay7/hybrid-fso-qkd-5g-slicing">Hybrid FSO + QKD + 5G Slicing</a></h3>
      <p>Simulation of free-space optical links with <b>BB84 quantum key distribution</b> and 5G network slicing under atmospheric turbulence.</p>
      <sub><code>MATLAB</code> &nbsp; <code>FSO</code> &nbsp; <code>QKD</code> &nbsp; <code>5G</code></sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/EAbijay7/FHSS-LoRa-Telemetry-System">FHSS LoRa Telemetry</a></h3>
      <p>Lab-scale telemetry prototype combining LM35 temperature sensing, LoRa (SX1276) and controller-level deterministic <b>frequency hopping</b>.</p>
      <sub><code>C++</code> &nbsp; <code>Arduino</code> &nbsp; <code>LoRa</code> &nbsp; <code>FHSS</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/EAbijay7/Multi-Standard-YANG-Validator">Multi-Standard YANG Validator</a></h3>
      <p>Standards-aware YANG validation framework covering <b>IETF, BBF, IEEE and ITU-T</b> workflows, with automated reporting. Built on pyang.</p>
      <sub><code>Python</code> &nbsp; <code>pyang</code> &nbsp; <code>Tooling</code></sub>
    </td>
    <td width="50%" valign="top">
      <h3>Mini RISC-V Processor</h3>
      <p>Compact Verilog processor covering datapath, control, ALU, registers and RTL verification.</p>
      <sub><code>Verilog</code> &nbsp; <code>RTL</code> &nbsp; <code>Architecture</code> &nbsp; · &nbsp; <i>repo coming soon</i></sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Also in progress</b></summary>
<br>

- **Event-driven FIR/IIR filter bank** for spiking neural signal processing (DSP, neuromorphic)
- **Gesture-based music control** on an 8051 microcontroller
- **Hybrid wireless link research** across optical, acoustic and RF channels (MATLAB)

</details>

<br>

## Research interests

- **Physical-layer performance analysis of hybrid dual-hop underwater-terrestrial communication links**: channel modelling and link performance across FSO, UWOC, UAC and RF.
- **Event-driven FIR/IIR filtering for spiking neural signal processing**: efficient architectures for neuromorphic applications.

<br>

## Toolbox

<table>
  <tr>
    <td><b>Hardware design</b></td>
    <td>
      <img src="https://img.shields.io/badge/Verilog-0b1f2a?style=flat-square" alt="Verilog">
      <img src="https://img.shields.io/badge/Cadence_Virtuoso-0b1f2a?style=flat-square" alt="Cadence Virtuoso">
      <img src="https://img.shields.io/badge/ModelSim-0b1f2a?style=flat-square" alt="ModelSim">
      <img src="https://img.shields.io/badge/LTspice-0b1f2a?style=flat-square" alt="LTspice">
    </td>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-0b1f2a?style=flat-square&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/C-0b1f2a?style=flat-square&logo=c&logoColor=white" alt="C">
      <img src="https://img.shields.io/badge/C++-0b1f2a?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
      <img src="https://img.shields.io/badge/MATLAB-0b1f2a?style=flat-square&logo=mathworks&logoColor=white" alt="MATLAB">
      <img src="https://img.shields.io/badge/R-0b1f2a?style=flat-square&logo=r&logoColor=white" alt="R">
    </td>
  </tr>
  <tr>
    <td><b>Embedded</b></td>
    <td>
      <img src="https://img.shields.io/badge/ESP32-0b1f2a?style=flat-square&logo=espressif&logoColor=white" alt="ESP32">
      <img src="https://img.shields.io/badge/Arduino-0b1f2a?style=flat-square&logo=arduino&logoColor=white" alt="Arduino">
      <img src="https://img.shields.io/badge/8051-0b1f2a?style=flat-square" alt="8051">
      <img src="https://img.shields.io/badge/LoRa-0b1f2a?style=flat-square" alt="LoRa">
      <img src="https://img.shields.io/badge/SPI-0b1f2a?style=flat-square" alt="SPI">
    </td>
  </tr>
  <tr>
    <td><b>Workflow</b></td>
    <td>
      <img src="https://img.shields.io/badge/Linux-0b1f2a?style=flat-square&logo=linux&logoColor=white" alt="Linux">
      <img src="https://img.shields.io/badge/WSL-0b1f2a?style=flat-square" alt="WSL">
      <img src="https://img.shields.io/badge/Git-0b1f2a?style=flat-square&logo=git&logoColor=white" alt="Git">
    </td>
  </tr>
</table>

<br>

## GitHub activity

<p align="left">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=EAbijay7&show_icons=true&hide_border=true&theme=transparent&title_color=2a9d8f&icon_color=2a9d8f&text_color=8b98a5&count_private=true" alt="GitHub stats">
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=EAbijay7&layout=compact&hide_border=true&theme=transparent&title_color=2a9d8f&text_color=8b98a5" alt="Top languages">
</p>

<br>

## Contact

<a href="https://github.com/EAbijay7"><img src="https://img.shields.io/badge/GitHub-EAbijay7-0b1f2a?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>

<sub>Every project repository is being rebuilt with real source, documentation, diagrams, simulation results and hardware photos.</sub>
