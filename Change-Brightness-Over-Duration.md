# Change Brightness Over Duration

This feature allows you to smoothly adjust the brightness of one or more dimmable devices over a configurable period in Homey. The Flow Action Card can be configured to target specific devices or zones, making it ideal for gradually transitioning brightness levels in your smart lighting setup.

---

## Overview

The **"Change Brightness Over Duration"** functionality is part of Homey's Flow system. You can use it to control the brightness of dimmable devices, either individually or across multiple devices within a zone. This is useful for creating smooth transitions, such as dimming lights before bed or gradually increasing brightness in the morning.

---

## Features

- **Device/Zone Selection**: You can apply this action to a single device or a group of dimmable devices in a zone.
- **Smooth Brightness Transition**: Adjust the brightness gradually over a user-defined period.
- **Adjustable Duration**: Control how long the transition takes, from fractions of a second to up to 20 seconds.
- **Synchronized Dimming**: All devices selected will dim in sync if multiple devices are chosen.

---

## How to Use

### 1. Adding the Flow Action Card

1. Open the **Flow Editor** in Homey.
2. In the **Then** section, click the **+** to add an action.
3. Choose the **"Change Brightness Over Duration"** card.

### 2. Configuring the Flow Card

After selecting the card, you will be presented with the following options:

#### a) Select Dimmable Device or Zone
- **Device Selection**: Start typing the name of the device you wish to dim. Only devices that support dimming (with the `dim` capability) will appear.
- **Zone Selection**: You can also select an entire zone (e.g., "Living Room") if you want to adjust the brightness for all dimmable devices within that area.

#### b) Set Target Brightness
- Use the slider to set the brightness level. Values range from 0% (completely off) to 100% (full brightness).

#### c) Set the Duration
- Specify the time over which the brightness will change. The duration can be anywhere from **0.333 seconds** to **20 seconds**.

---

## Example Use Cases

### Gradually Dim Lights Before Bed

1. Create a flow that triggers at 10:00 PM.
2. Select all bedroom lights (zone).
3. Set the brightness to 0% over 10 seconds.
   
This will gradually turn off the lights, creating a smooth transition to darkness for bedtime.

### Slowly Brighten Lights in the Morning

1. Create a flow to trigger in the morning.
2. Select all lights in the living room zone.
3. Set the brightness to 70% over 5 seconds.
   
This will smoothly increase the brightness, simulating a sunrise effect.