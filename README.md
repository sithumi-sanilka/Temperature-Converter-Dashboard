
# Temperature Conversion Dashboard

An interactive temperature conversion dashboard
developed using Node-RED and FlowFuse Dashboard 2.0.
The system provides real-time temperature conversion
between Celsius, Fahrenheit, and Kelvin through a
interactive user interface.

---

## Project Overview

The objective of this project is to develop a
user-friendly temperature conversion system using
Node-RED's flow-based programming environment.

The system combines JavaScript-based conversion
logic with a custom graphical dashboard, allowing
users to enter temperature values, select measurement
units, visualize results, and maintain a history
of previous conversions.

---

## Key Features

- Real-time temperature conversion
- Celsius, Fahrenheit, and Kelvin support
- Interactive temperature unit selection
- Temperature indicator
- Conversion history with timestamps

---

## System Architecture

The system consists of three main Node-RED nodes:

- UI Template Node
- Function Node
- Debug Node

```mermaid
flowchart LR
    A[Dashboard UI] -->|Temperature and Unit| B[Conversion Logic]
    B -->|Converted Results| A
    B --> C[Debug Node]
    A --> D[Browser LocalStorage]
```

### UI Template Node

Responsible for the graphical interface, user
inputs, temperature visualization, conversion
history, and interactive dashboard controls.

### Function Node

Processes the received temperature values,
performs mathematical conversions, validates
inputs, and returns the calculated results
to the dashboard.

### Debug Node

Displays processed messages for system
monitoring, debugging, and verification.

---

## Dashboard Screenshots

### Main Dashboard

![Main Dashboard](screenshots/dashboard.png)

### Temperature Indicator

![Temperature Indicator](screenshots/temperature-indicator.png)

### Conversion History

![Conversion History](screenshots/conversion-history.png)

### Node-RED Flow

![Node-RED Flow](screenshots/node-red-flow.png)

### Input Validation

![Input Validation](screenshots/input-validation.png)

---

## Temperature Conversion Logic

The system uses Celsius as an intermediate
temperature unit to simplify the conversion
process.

### Supported Conversion Formulas

| Conversion | Formula |
|---|---|
| Celsius to Fahrenheit | F = (C × 9/5) + 32 |
| Celsius to Kelvin | K = C + 273.15 |
| Fahrenheit to Celsius | C = (F − 32) × 5/9 |
| Kelvin to Celsius | C = K − 273.15 |

Temperatures below absolute zero are rejected
to prevent physically invalid results.

---

## Temperature Visualization

The horizontal temperature indicator displays
the current temperature in Celsius using a
gradient-based visual scale.

The indicator operates within a visualization
range of -50°C to 100°C.

| Temperature Range | Classification |
|---|---|
| Below 0°C | Freezing |
| 0°C to below 15°C | Cold |
| 15°C to below 30°C | Moderate |
| 30°C to below 45°C | Hot |
| 45°C and above | Very Hot |

These classifications are descriptive categories
used by the dashboard.

Values outside the visualization range remain
available in the conversion results.

---

## Conversion History

The dashboard maintains the latest 50 successful
manually submitted temperature conversions.

Each record contains:

- Original temperature value
- Input temperature unit
- Converted Celsius value
- Converted Fahrenheit value
- Converted Kelvin value
- Conversion date and time

The history is stored using browser LocalStorage,
allowing records to remain available after
refreshing or reopening the dashboard.

The Clear History button removes all saved
conversion records.

---

## Installation and Setup

### Prerequisites

- Node.js
- npm
- Node-RED
- FlowFuse Dashboard 2.0

### Step 1: Install Node-RED

```bash
npm install -g node-red
```

### Step 2: Start Node-RED

```bash
node-red
```

### Step 3: Open Node-RED Editor

Open the following URL in a web browser:

http://localhost:1880

### Step 4: Install Dashboard Package

Navigate to:

Menu > Manage Palette > Install

Search for and install:

@flowfuse/node-red-dashboard

### Step 5: Import Project Flow

Download the JSON file from:

[Temperature Converter Flow](flows/temperature-converter.json)

Navigate to:

Menu > Import > Select a file to import

Select the downloaded JSON file and import
the project into Node-RED.

### Step 6: Deploy the Project

Click the Deploy button.

### Step 7: Open Dashboard

http://localhost:1880/dashboard/page1

The dashboard path may vary depending on
the imported page configuration.

---

## Functional Test Cases

| Input | Celsius | Fahrenheit | Kelvin |
|---|---:|---:|---:|
| 25°C | 25.00 | 77.00 | 298.15 |
| 100°C | 100.00 | 212.00 | 373.15 |
| 32°F | 0.00 | 32.00 | 273.15 |
| 300 K | 26.85 | 80.33 | 300.00 |
| -40°C | -40.00 | -40.00 | 233.15 |
| -273.15°C | -273.15 | -459.67 | 0.00 |
| -300°C | Invalid | Invalid | Invalid |

---

## Project Demonstration

[Watch the Demonstration Video](demo/demonstration.mp4)

---

## Learning Outcomes

Through the development of this project,
practical experience was gained in:

- Flow-based programming using Node-RED
- JavaScript data processing
- Frontend and backend integration
- Reactive dashboard development
- User interface design
- Input validation and error handling
- Browser-based data persistence
- System testing and debugging

---

## Acknowledgement

This project was developed as part of a technical
assignment provided by SLT Telecom, providing
an opportunity to gain practical experience in
Node-RED application development and interactive
dashboard design.
