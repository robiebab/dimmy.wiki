This feature allows you to adjust both the brightness and color temperature of dimmable lights based on the ambient LUX (light) level. The system dynamically controls the brightness and temperature between user-defined minimum and maximum values over a set duration, based on the ambient LUX value and a configurable threshold.

---

## Overview

The **"Adjust Brightness and Temperature Based on LUX Over Time"** Flow Action Card in Homey enables automated control over both light brightness and temperature. This is useful for ensuring your lights adapt to changing ambient light conditions, creating a more natural lighting experience in your home. If the LUX value is above a certain threshold, the lights can dim or turn off, while low LUX levels will cause the lights to brighten and adjust the color temperature.

### Key Features

- **LUX-based Control**: Adjust both brightness and color temperature based on ambient LUX readings.
- **Min/Max Brightness and Temperature**: Define a range for both brightness and color temperature.
- **Dynamic Transition**: The brightness and temperature values gradually change over a configurable time period.
- **Device or Zone Selection**: You can apply adjustments to either a single device or all dimmable devices within a zone.

---

## How to Use

### 1. Add the Flow Action Card

1. Open the **Flow Editor** in Homey.
2. In the **Then** section, click the **+** to add an action.
3. Select the **"Adjust Brightness and Temperature Based on LUX Over Time"** card.

### 2. Configure the Flow Card

Once the card is added to your flow, configure it with the following settings:

#### a) Select Dimmable Device or Zone
- **Device Selection**: Choose the dimmable device you wish to control. Only devices with both `dim` and `light_temperature` capabilities will appear.
- **Zone Selection**: Select a zone (e.g., "Living Room") to control all dimmable lights with adjustable color temperature in that area.

#### b) Set Minimum and Maximum Brightness
- **Min Brightness**: Define the lowest brightness level for the device (0% to 100%).
- **Max Brightness**: Set the highest brightness level for the device (0% to 100%).

#### c) Set the Color Temperature
- **Set Temperature**: Define the target color temperature as a percentage (0% to 100%).

#### d) Set the Duration
- Specify the time (in seconds) for the brightness and temperature transition. You can set a duration between **0.333 seconds** and **20 seconds**.

#### e) Set the LUX Values
- **LUX Value**: The current LUX value, often measured by a LUX sensor in the room.
- **LUX Threshold**: Define the LUX threshold. When the LUX value exceeds this threshold, the lights will dim or turn off.

---

## Example Use Cases

### 1. Automatically Adjust Lighting for Day and Night

1. Create a flow that triggers based on the ambient LUX level.
2. Set the LUX threshold to 300 lux (for daytime).
3. Set the brightness to 0% when the LUX level is above the threshold and increase brightness as the LUX value decreases.

**Effect**: This will automatically dim the lights during the day when natural light is sufficient and brighten them in the evening.

### 2. Warm Light at Night and Cool Light During the Day

1. Create a flow that adjusts both brightness and color temperature based on the ambient light.
2. Set the color temperature to a warm 30% for evening (low LUX) and a cool 70% for daytime (high LUX).
3. Gradually transition the brightness and color temperature as the LUX value changes.

**Effect**: This creates a more natural lighting experience by adjusting the light’s color and brightness based on the time of day.