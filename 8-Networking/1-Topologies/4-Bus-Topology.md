# Bus Topology 

**Resources:** [Bus (computing)](https://en.wikipedia.org/wiki/Bus_%28computing%29) [What is a Bus?](https://www.lenovo.com/gb/en/glossary/bus/?orgRef=https%253A%252F%252Froadmap.sh%252F&srsltid=AfmBOoocoXVvqdupLu13XAm0FZMOHjRtjnnCCFxa59tEa-bQwhiVhac2)

**YouTube:** [Computer Buses](https://www.youtube.com/watch?v=aBCaCrC3z0k)

---

## Table of Contents
1. [What is a Bus?](#1-what-is-a-bus)
2. [The Three Functional Buses](#2-the-three-functional-buses)
3. [Types of Buses by Role](#3-types-of-buses-by-role)
4. [Parallel vs Serial Buses](#4-parallel-vs-serial-buses)
5. [Bus Speed, Width & Bandwidth](#5-bus-speed-width--bandwidth)
6. [Bus Multiplexing](#6-bus-multiplexing)
7. [How Devices Share a Bus](#7-how-devices-share-a-bus)
8. [History & Evolution](#8-history--evolution)
9. [Bus vs Network — What Counts as a Bus?](#9-bus-vs-network--what-counts-as-a-bus)
10. [Advantages & Disadvantages](#10-advantages--disadvantages)
11. [Common Bus Examples](#11-common-bus-examples)
12. [Quick Revision Cheat Sheet](#12-quick-revision-cheat-sheet)
13. [Sources](#sources)

---

## 1. What is a Bus?

A **bus** is a **communication system that transfers data between components** inside a computer (or between computers).

- Historically also called a **data highway** or **databus**.
- The name comes from electrical **busbars** — power distribution bars. The early Australian CSIRAC computer even called its bus the "digit trunk".
- A bus is **both hardware and software**:
  - **Hardware** → wires, PCB traces, optical fibre, expansion slots
  - **Software** → the **communication protocol** that decides *who* may transmit *when*
- At its core it is a **shared pathway**: many devices are attached, so a protocol is needed to avoid conflicts.

```
        ┌───────┐      ┌────────┐      ┌────────┐      ┌────────┐
        │  CPU  │      │ Memory │      │  I/O 1 │      │  I/O 2 │
        └───┬───┘      └───┬────┘      └───┬────┘      └───┬────┘
            │              │               │               │
  ══════════╧══════════════╧═══════════════╧═══════════════╧══════  Address bus
  ══════════╧══════════════╧═══════════════╧═══════════════╧══════  Data bus
  ══════════╧══════════════╧═══════════════╧═══════════════╧══════  Control bus
```

---

## 2. The Three Functional Buses

A classic **system bus** is made of three groups of lines:

| Bus | Carries | Direction | Key point |
|---|---|---|---|
| **Address bus** | *Where* — the memory/I/O location | CPU → devices (one-way) | Width decides how much memory can be addressed |
| **Data bus** | *What* — the actual data value | Two-way (bidirectional) | Width decides how many bits move per transfer |
| **Control bus** | *How/when* — read/write, clock, interrupts, RAS/CAS, etc. | Both ways | Coordinates every transfer |

### Address bus — the maths
- An **n-bit address bus** can address **2ⁿ locations**.
- Example: **32-bit** → 2³² = **4,294,967,296** locations → with 1 byte each ≈ **4 GB**.
- Early CPUs used **one physical wire per address bit** (16-bit bus = 16 wires).

### Data bus
- The simplest system bus has separate input-data, output-data and address lines.
- To save cost, most microcomputers use a **bidirectional data bus** — the same wires carry input and output at different times.
- Often a full **word** (entire bus width) is read/written even if you only need one byte; the controller picks out the needed byte.
  - e.g., **VESA Local Bus** omits the 2 lowest address bits → only aligned 32-bit transfers.

### Real example — STEbus (64 pins)
| Purpose | Wires |
|---|---|
| Data (8-bit) | 8 |
| Address (20-bit) | 20 |
| Control | 21 |
| Power | 15 |

---

## 3. Types of Buses by Role

| Type | Also called | Connects | Examples |
|---|---|---|---|
| **System bus** | Internal bus, internal data bus, memory bus | CPU ↔ main memory | Front-side bus |
| **Memory bus** | — | Memory controller ↔ RAM | SDRAM generations, RDRAM |
| **Expansion bus** | Peripheral bus | Motherboard ↔ add-in cards & peripherals | PCI, PCIe, ISA |
| **External bus** | — | Computer ↔ external devices | USB, Thunderbolt, FireWire |

> **Lenovo's simplified view:** system buses (CPU ↔ memory), local buses (internal peripherals like drives to the system board), and peripheral buses (external devices like keyboards, mice, monitors).

**Memory bus notes**
- Originally general-purpose buses (VMEbus, S-100) were used.
- Modern memory buses connect **directly to DRAM chips** to cut **latency**; they are defined by **JEDEC** standards.

---

## 4. Parallel vs Serial Buses

| | **Parallel bus** | **Serial bus** |
|---|---|---|
| How data moves | Several bits at once on many wires | One bit at a time (bit-serial) |
| Wires | Many | Few (min. 1, e.g. 1-Wire, UNI/O) |
| Problems at high speed | **Timing skew**, crosstalk, EMI, power use | Essentially no skew or crosstalk |
| Speed in practice | Limited as clock rises | Often **faster overall** despite fewer wires |
| Topology | Multidrop (shared) | Daisy-chain or hub / point-to-point |
| Examples | PCI, PATA (IDE), ISA, SCSI | USB, SATA, PCIe, FireWire, I²C, SPI |

**Why the industry moved to serial**
- Parallel buses get harder to run fast because the bits on different wires arrive at slightly different times (**skew**).
- **Moore's law** made it cheap to put **SerDes** (serializer/deserializer) circuits on chips, making fast serial links practical.
- A partial fix for parallel buses was **double pumping** (transferring on both clock edges).

---

## 5. Bus Speed, Width & Bandwidth

| Term | Meaning |
|---|---|
| **Frequency (clock speed)** | Clock cycles per second, in Hz / MHz / GHz |
| **Transfers per cycle** | **SDR** = 1 per cycle, **DDR** = 2 per cycle (DDR mostly seen in RAM; PCIe uses SDR) |
| **Bus width** | Bits transferred per transfer (≈ number of data wires if each carries 1 bit) |
| **Bandwidth** | Data transfer rate (bits or bytes per second) |

### 📐 Formula

```
Data rate (bits/s) = Bus width (bits) × Clock frequency (Hz) × Transfers per cycle
```

**Worked example:** 64-bit bus, 100 MHz, DDR
→ 64 × 100,000,000 × 2 = **12.8 Gbit/s** = **1.6 GB/s**

### Going beyond the formula
- **PAM4 modulation** (used in newer PCIe): sends **2 bits per symbol**, increasing speed *without* raising the clock frequency.
- **Encoding overhead** lowers the real rate, e.g. **128b/130b** encoding — 130 bits sent for every 128 bits of real data (the extra bits help with error handling/sync).
- Lenovo notes: more lines in a bus → more bandwidth → generally better performance.

---

## 6. Bus Multiplexing

**Multiplexing = reusing the same wires for different things at different times** → fewer pins, lower cost.

### a) Address multiplexing (DRAM)
- Introduced widely starting with the **Mostek 4096 DRAM**.
- The address is split in **two halves** sent on alternate bus cycles → **halves** the address lines needed.
  - e.g., a 32-bit address over 16 lines.
- Two control signals tell the DRAM which half is on the bus:
  - **RAS** — Row Address Strobe (first half)
  - **CAS** — Column Address Strobe (second half)

### b) Address/Data multiplexing
- The **same pins carry the address first, then the data**.
- Used by **conventional PCI** and the **Intel 8086**.

### c) Serial buses = ultimate multiplexing
- Every address and data bit goes one at a time through a **single pin** (or one differential pair).

---

## 7. How Devices Share a Bus

Protocols/mechanisms used for exchanging data (both sources):

| Mechanism | Idea |
|---|---|
| **Polling / busy waiting** | CPU repeatedly checks whether the device is ready — simple but wastes CPU time |
| **Interrupts** | Device signals the CPU when it's ready; interrupts are **prioritised** since the CPU handles one at a time |
| **DMA (Direct Memory Access)** | Device moves data to/from memory **without the CPU**, boosting performance |
| **Channel controllers** | Small dedicated I/O computers (IBM 709, 1958) that run bus operations themselves |
| **Bus mastering** | A device other than the CPU takes control of the bus |
| **Daisy chain** | Simple priority scheme — signals pass through devices in physical/logical order |
| **Memory-mapped I/O** | Devices appear as memory addresses (DEC **Unibus**, PDP-11, ~1969) |
| **Port-mapped I/O** | Separate instructions for I/O (`in`/`out`) vs memory (`mov`) — e.g. **IBM PC** |
| **Clock signals** | Synchronise when transfers happen |

**Related problems:** *bus contention* (two devices driving the bus at once), *bus error*, *wait states* (CPU pauses for a slower device).

---

## 8. History & Evolution

```
1950s–60s          1970s–80s              1980s–90s               ~2001 onward
─────────          ──────────             ──────────              ────────────
Wire bundles  ──►  1st gen micro buses ──► 2nd gen buses      ──► 3rd gen buses
Separate           S-100 (Altair 8800)     NuBus, PCI, AGP         HyperTransport,
memory & I/O       Passive backplane       Separate CPU/memory     InfiniBand, PCIe,
buses              Single shared clock     & peripheral sides      CXL — network-like
```

### Early buses
- Bundles of wires; usually **one memory bus + separate peripheral buses**, each with its own instructions, timings and protocols.
- I/O done by **busy waiting** → wasteful → led to **interrupts**.
- High-end systems added **channel controllers** (IBM 709, 1958; Control Data similar).
- Memory and I/O buses were later merged into a **unified system bus** for modularity.

### First generation (microcomputers)
- Essentially a **passive backplane** wired straight to CPU pins (or via buffers).
- Devices read/written like memory, everything timed by **one central clock**.
- Started with the **S-100 bus** in the **Altair 8800**.
- ❌ **Drawbacks:**
  - All devices had to run at the **same speed** → faster CPUs needed wait states or slowed down.
  - Configuration needed many **jumpers** (addresses, IRQs, priorities).

### Second generation (e.g. NuBus, PCI)
- Split into **two address spaces**: CPU + memory on one side, peripherals on the other, linked by a **bus controller**.
- CPU side could evolve independently; devices could talk **without CPU involvement**.
- Wider data paths: **8-bit → 16/32-bit**.
- Jumpers replaced by software setup → **Plug and Play**.
- ❌ Still one speed for everyone on the bus → CPUs/memory outpaced buses → systems **starved for data**.
  - Video cards outgrew PCI → **AGP** was added just for graphics → by **2004** AGP was outgrown and replaced by **PCI Express**.
- External storage got its own buses: **SCSI**, **IDE** → most expansion slots became empty.

### Third generation (~2001+)
- **HyperTransport**, **InfiniBand**, PCIe.
- Flexible physical links — work both **inside** a machine and **between** machines.
- Look more like a **network** than a classic bus: more protocol overhead, but **multiple devices can use them at once**.
- Much of the complexity moved into **software**.

### Modern / open efforts
- **Wishbone** — open-source hardware bus, avoiding patent/legal limits.
- **CXL (Compute Express Link)** — open standard for fast CPU↔device and CPU↔memory links in data centres.

---

## 9. Bus vs Network — What Counts as a Bus?

- **Ethernet** and other network links are usually **not** called buses (though the difference is mostly conceptual).
- A traditional defining trait: **the bus supplies power** to attached hardware (echoing the busbar origin).
  - So RS-232, Centronics/IEEE 1284 and Ethernet are **not** buses (devices need their own power).
  - **USB** can supply power, though many devices use a separate supply.
- **Exception — avionics:** ARINC 429, ARINC 629, MIL-STD-1553B and STANAG 3910 are called data buses even without supplying power.
  - **Simplex** (one transmitter, e.g. ARINC 429) vs **half-duplex** (all units can transmit at different times, e.g. MIL-STD-1553B).

---

## 10. Advantages & Disadvantages

### ✅ Advantages
- **Efficient sharing** of data and resources among components.
- One standard pathway links CPU, RAM, ROM and I/O with fewer bottlenecks than ad-hoc hard wiring.
- Easy to **add new components** (expansion slots, plug-in devices).
- Minimal setup → quick deployment.
- Enables more powerful hardware configurations and multitasking.

### ❌ Disadvantages
- **Shared bandwidth** — many devices on one bus can limit throughput (a **bottleneck**).
- **Scalability** gets harder as systems grow more complex.
- On older designs, **all devices must run at the same speed**.
- Parallel buses suffer **skew, crosstalk, EMI** at high speeds.
- Complex designs can be **hard to troubleshoot**.
- Managing a bus architecture can add cost.

### Where bus architectures are used
Computers, embedded systems, industrial automation, telecoms, **automotive** (e.g. CAN bus connecting sensors to a main controller in vehicles), medical equipment.

---

## 11. Common Bus Examples

### Internal / expansion (older, mostly parallel)
| Bus | Notes |
|---|---|
| **ISA** | Industry Standard Architecture — original PC expansion bus |
| **EISA** | Extended ISA, developed by the "Gang of Nine" |
| **MCA** | IBM MicroChannel |
| **VLB** | VESA Local Bus — aligned 32-bit transfers only |
| **PCI** | Conventional PCI — multiplexes address & data pins |
| **AGP** | Dedicated graphics port; replaced by PCIe |
| **NuBus** | Second-gen bus (IEEE 1196) |
| **S-100** | Altair 8800 (IEEE 696) |
| **Unibus / Q-Bus** | DEC PDP-11 and VAX |
| **VMEbus** | VERSAmodule Eurocard bus |
| **PATA / IDE** | Hard disk & optical drive attachment |
| **SCSI** | Disk & tape attachment |

### Modern serial
| Bus | Typical use |
|---|---|
| **PCI Express (PCIe)** | High-speed internal cards (GPUs, NVMe SSDs) |
| **SATA** | HDDs, SSDs, optical drives |
| **USB** | External devices |
| **Thunderbolt** | High-speed external devices/displays |
| **HyperTransport** | CPU interconnect |
| **CXL** | Data-centre CPU↔device/memory |
| **I²C, I3C, SPI, SMBus, 1-Wire** | Low-speed chip-to-chip on boards |
| **AXI** | On-chip (SoC) interconnect |

### Field / industrial buses (serial, often RS-485 based)
**CAN bus**, **Modbus**, **ARINC 429**, **MIL-STD-1553**, **IEEE 1355**

---

## 12. Quick Revision Cheat Sheet

- **Bus** = shared communication pathway + protocol.
- **Address** = where · **Data** = what · **Control** = how/when.
- **n-bit address bus → 2ⁿ locations** (32-bit ≈ 4 GB).
- **Bandwidth = width × frequency × transfers/cycle.**
- **SDR** = 1 transfer/cycle, **DDR** = 2 transfers/cycle.
- **Parallel** = many wires, skew problems · **Serial** = fewer wires, faster in practice.
- **Multiplexing** saves pins: RAS/CAS in DRAM; shared address/data pins in PCI & 8086.
- **DMA** = device ↔ memory without the CPU.
- **Interrupts** replaced wasteful **polling**.
- **Evolution:** S-100 → ISA → PCI → AGP → **PCIe** (2004 onward).
- **Classic bus trait:** supplies power to devices (why Ethernet isn't a "bus").
- **Main weakness:** shared bandwidth → bottleneck.

---

## Sources

- [Bus (computing) — Wikipedia](https://en.wikipedia.org/wiki/Bus_(computing))
- [What is a bus? — Lenovo UK Glossary](https://www.lenovo.com/gb/en/glossary/bus/)
- [YouTube video (aBCaCrC3z0k)](https://www.youtube.com/watch?v=aBCaCrC3z0k) — *could not be accessed while compiling these notes; content not included.*