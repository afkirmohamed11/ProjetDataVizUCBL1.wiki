# Story Flow: *From Your Laptop to Massive Data Centers*

The goal of this project is to take the user on a guided journey — from everyday digital actions on personal devices to large-scale data centers — and make the environmental and energy impact of data **visible, concrete, and understandable**.

---

## Section 1 — Why It Matters: Data in Our Daily Lives

### Key Message

We generate and consume data constantly — through browsing, streaming, messaging, and online shopping. These seemingly invisible actions rely on physical infrastructure and consume energy.

### What to Visualize

#### Simple Counter Dashboard

* Daily global data traffic (e.g., Exabytes per day)
* Number of emails sent per second
* Hours of video streaming per day

#### Energy per Digital Action

* Animated counters showing energy per action

  * One Google search ≈ *X joules*
  * One hour of video streaming ≈ *Y kWh*

#### Illustration

* Small device icons (laptop, smartphone)
* Power bars filling as usage increases

---

## Section 2 — Inside Your Device: How Much Energy Does It Use?

### Key Message

Although personal devices appear small, each internal component consumes energy. Data-intensive tasks significantly increase this consumption.

### What to Visualize

#### Laptop Energy Breakdown (Datavizta data)

* CPU
* Screen
* GPU
* Wi-Fi
* Disk

Displayed as:

* Interactive stacked bar chart or donut chart

#### Interactions

* Hover over a component (e.g., CPU) to display energy consumption per task
* Toggle between *idle* and *active* usage scenarios

#### Comparison Chart

* Idle vs active data usage energy consumption

---

## Section 3 — When Data Leaves Your Device: Network & Cloud

### Key Message

Data does not travel instantly or freely. Routers, switches, base stations, and network infrastructure operate continuously and consume energy at every step.

### What to Visualize

#### Animated Data Journey Map

* Laptop → ISP node → Core network → Data center
* Pulsing energy indicators following the data flow

#### Energy Cost per MB / GB Transferred

* Line chart or infographic
* Values sourced from Google efficiency reports or academic datasets

#### Traffic vs Energy

* Visualization showing how peak network traffic correlates with energy consumption spikes

---

## Section 4 — Servers & Data Centers: The Engines Behind the Internet

*(California & Portugal — AFKIR)*

### Key Message

Servers are responsible for storage, computation, and data delivery. Their energy consumption vastly exceeds that of individual devices.

### What to Visualize

#### Server Consumption Breakdown (Portugal dataset)

* CPU
* Memory
* Disks
* Cooling systems

Displayed using:

* Sankey diagram illustrating energy flows

#### Server vs Laptop Consumption

* Side-by-side bar charts

#### Performance vs Energy Efficiency

* Scatter plot comparing older and newer servers
* Trend lines showing efficiency improvements over time

#### Interactive Map

* Data center locations
* Energy intensity overlay by region

---

## Section 5 — Big Picture: Data Center Efficiency & Its Limits

*(Lokmane)*

### Key Message

While companies like Google continuously improve efficiency, total energy consumption keeps increasing due to rising global data demand.

### What to Visualize

#### Power Usage Effectiveness (PUE) Over Time

* Line chart using Google data
* Comparison between industry averages and Google’s best performance

#### Efficiency Gains vs Data Growth

* Dual-axis chart:

  * X-axis: Years
  * Left Y-axis: PUE (decreasing)
  * Right Y-axis: Global data traffic (increasing)

#### Estimated CO₂ Emissions

* Conversion from kWh to kg of CO₂
* World map or globe highlighting regional emission intensity

---

## Section 6 — UCBL1 Data Center: A Case Study

### Key Message

Local, real-world data provides tangible insight into energy consumption patterns beyond global estimates.

### What to Visualize

#### University Data Center Consumption by Section

* Building schematic heatmap
* Sections sized proportionally to energy usage

#### Time Series Analysis

* Daily and weekly consumption patterns
* Highlight peaks related to student activity or academic periods

#### Comparisons

* University data center vs:

  * Small business server
  * Cloud data center

#### Benchmarking

* Performance per watt
* Impact of cooling systems on total consumption

---

## Section 7 — What We Can Do: Solutions & Future Roadmap

### Key Message

Understanding energy consumption enables action — from individual behavior changes to infrastructure and software optimization.

### What to Visualize

#### List of Solutions and Their Impact

* Energy-efficient code
* Gray vs green hosting
* Sleep and power-saving modes
* Edge computing
* Dynamic cooling systems

#### “What If” Scenarios

* Interactive sliders:

  * Reduce data traffic by 10%, 20%, 50%
  * Increase infrastructure efficiency
* Visualize projected energy savings in real time

#### Personal Action Score

* User inputs:

  * Daily online time
  * Streaming habits
  * Cloud usage
* Output:

  * Estimated annual personal data energy footprint
