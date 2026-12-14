# PHYSICAL DESIGN

## 1. Introduction

Physical Design is an important stage in the VLSI design process. It involves converting a synthesized gate-level netlist into a physical layout that can be manufactured on a semiconductor chip.

It determines the actual placement of standard cells, memory blocks and other components on the chip, along with the routing of electrical connections between them.

The main objective of Physical Design is to create a layout that satisfies timing, power, area and manufacturing requirements.

## 2. Basic Concepts of Physical Design

### 2.1 Netlist

A netlist is a representation of an electronic circuit that describes the components and their electrical connections.

After logic synthesis, the design is represented as a gate-level netlist containing logic gates and their interconnections.

### 2.2 Floorplanning

Floorplanning is the first major stage of Physical Design. It defines the overall arrangement of major blocks within the chip.

It includes:
- Determining the chip and core area.
- Placing major functional blocks.
- Planning input and output locations.
- Reserving space for power distribution.

A good floorplan helps improve chip performance and reduces routing difficulties.

### 2.3 Power Planning

Power planning involves creating a power distribution network to supply stable power and ground connections to the cells on the chip.

It generally uses power rings, power stripes and power rails.

Proper power planning helps reduce voltage drops and ensures reliable circuit operation.

### 2.4 Placement

Placement is the process of positioning standard cells and other components in the available chip area.

The main objectives are:
- Reduce the total wire length.
- Improve timing performance.
- Avoid congestion.
- Maintain efficient area utilization.

Placement may involve global placement followed by detailed placement.

### 2.5 Clock Tree Synthesis (CTS)

Clock Tree Synthesis is the process of building a clock distribution network to deliver clock signals to sequential elements such as flip-flops.

Its main objective is to minimize clock skew and manage clock latency.

A properly designed clock tree helps ensure synchronized operation of sequential circuits.

### 2.6 Routing

Routing is the process of creating physical electrical connections between placed cells using metal layers.

It is generally divided into:

- **Global Routing:** Determines approximate routing paths and estimates routing resources.
- **Detailed Routing:** Creates the actual metal connections while following design rules.

Routing must satisfy electrical and manufacturing constraints.

### 2.7 Static Timing Analysis (STA)

Static Timing Analysis is a method used to verify whether a digital circuit meets its timing requirements without applying simulation test vectors.

It checks timing paths and identifies setup and hold timing violations.

### 2.8 Design Rule Check (DRC)

Design Rule Check verifies whether the physical layout follows the manufacturing rules specified by the semiconductor fabrication process.

It checks parameters such as spacing, width and enclosure requirements.

### 2.9 Layout Versus Schematic (LVS)

Layout Versus Schematic is a verification process that compares the physical layout with the original circuit representation.

It checks whether the layout has the correct components and electrical connections.

## 3. Physical Design Flow

The typical Physical Design flow includes:

1. **Netlist Input:** Receives the synthesized gate-level netlist.
2. **Floorplanning:** Defines the chip area and arrangement of major blocks.
3. **Power Planning:** Creates the power and ground distribution network.
4. **Placement:** Positions standard cells within the chip.
5. **Clock Tree Synthesis:** Builds the clock distribution network.
6. **Routing:** Creates electrical connections between the cells.
7. **Timing Analysis:** Checks whether timing requirements are satisfied.
8. **Physical Verification:** Performs checks such as DRC and LVS.
9. **Final Layout:** Generates the final layout data for manufacturing.

## 4. Tools Used in Physical Design

Commonly used industry tools include:

- **Cadence Innovus:** Used for digital implementation and Physical Design.
- **Synopsys IC Compiler II:** Used for place-and-route implementation.
- **OpenROAD:** An open-source tool for automated digital Physical Design.
- **KLayout:** Used for viewing and inspecting integrated circuit layouts.

## 5. Important Physical Design Parameters

Physical Design engineers focus on three major design parameters:

- **Power:** The electrical power consumed by the chip.
- **Performance:** The operating speed and timing behaviour of the circuit.
- **Area:** The physical silicon area occupied by the design.

These are commonly known as the PPA parameters: Power, Performance and Area.

## 6. Applications of Physical Design

Physical Design is used in the development of:

- Microprocessors.
- Microcontrollers.
- Memory chips.
- Application-Specific Integrated Circuits (ASICs).
- System-on-Chip (SoC) devices.
- Digital communication ICs.

## 7. Importance of Physical Design in VLSI

Physical Design transforms the logical representation of a circuit into a physical structure that can be manufactured.

It plays a major role in determining chip size, power consumption, timing performance and manufacturing reliability.

A well-optimized physical layout is essential for producing efficient and reliable integrated circuits.

## 8. Learning Objectives

Through this domain, students will learn:

- Fundamentals of Physical Design.
- Floorplanning and power planning.
- Standard cell placement and routing.
- Clock Tree Synthesis.
- Static Timing Analysis.
- Physical verification using DRC and LVS.
- Power, Performance and Area optimization.

## 9. Conclusion

Physical Design is the stage that connects logical circuit design with actual chip manufacturing. Understanding its concepts helps students learn how synthesized digital circuits are transformed into physical integrated circuits.
