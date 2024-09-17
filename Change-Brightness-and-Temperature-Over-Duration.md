This feature allows you to adjust both the brightness and color temperature of dimmable lights over a defined duration. You can control the brightness and temperature of a single device or multiple devices in a zone, making it perfect for creating lighting scenes that gradually change over time.

---

## Overview

The **"Change Brightness and Temperature Over Duration"** Flow Action Card in Homey enables you to smoothly transition both brightness and color temperature of dimmable devices. This can be applied to individual lights or entire zones, allowing for dynamic and gradual changes that enhance the ambiance of a room.

### Key Features

- **Control Both Brightness and Temperature**: Adjust the brightness and color temperature simultaneously for a more dynamic lighting experience.
- **Smooth Transition Over Time**: Define the duration of the transition, whether it's for a few seconds or a longer period.
- **Device or Zone Control**: Apply changes to individual devices or entire zones with multiple dimmable devices.

---

## How to Use

### 1. Add the Flow Action Card

1. Open the **Flow Editor** in Homey.
2. In the **Then** section, click the **+** to add an action.
3. Select the **"Change Brightness and Temperature Over Duration"** card.

### 2. Configure the Flow Card

Once the card is added to your flow, configure it with the following options:

#### a) Select Dimmable Device or Zone
- **Device Selection**: Choose the dimmable device you wish to control. Only devices that support both brightness (`dim`) and temperature (`light_temperature`) control will be shown.
- **Zone Selection**: If you wish to control all dimmable devices in a zone, select the relevant zone (e.g., "Living Room"). All devices in that zone with brightness and temperature control capabilities will be affected.

#### b) Set Brightness
- **Set Brightness**: Use the slider to define the target brightness level as a percentage (0% to 100%).

#### c) Set Temperature
- **Set Temperature**: Use the slider to define the target color temperature as a percentage (0% to 100%). A higher percentage means cooler light, while a lower percentage results in warmer light.

#### d) Set Duration
- **Set Duration**: Specify how long the brightness and temperature transition should take, from **0.333 seconds** to **20 seconds**.

---

## Example Use Cases

### 1. Create a Sunset Effect

1. Create a flow that triggers in the evening.
2. Set the brightness to gradually decrease to 30% and the color temperature to shift to a warm 20% over 10 seconds.
   
**Effect**: The lights will smoothly dim and become warmer, simulating a sunset effect in your living room.

### 2. Gradually Brighten and Cool the Lights in the Morning

1. Create a flow that triggers at sunrise.
2. Set the brightness to gradually increase to 80% and the temperature to a cool 70% over 15 seconds.
   
**Effect**: The lights will smoothly brighten and transition to cooler tones, helping you start your day.
