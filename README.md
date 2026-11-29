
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

![System Architecture](system_architecture.png)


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

## Project Demonstration

[Watch the Demonstration Video](demo/demonstration.mp4)

---

