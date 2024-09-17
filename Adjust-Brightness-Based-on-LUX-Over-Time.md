# Adjust Brightness Based on LUX Over Time

This feature allows you to adjust the brightness of one or more dimmable devices based on the ambient LUX (light) level. The brightness is dynamically set between a minimum and maximum value over a defined duration, depending on the LUX value and a user-defined threshold.

---

## Overview

The **"Adjust Brightness Based on LUX Over Time"** Flow Action Card in Homey is ideal for automating lighting based on the ambient light levels. If the LUX value is higher than a certain threshold, the lights can be dimmed or turned off. Conversely, if the LUX level is low, the lights can brighten up to the maximum brightness setting.

### Key Features

- **LUX-based Brightness Control**: Automatically adjusts the brightness based on ambient LUX readings.
- **Min/Max Brightness Settings**: Define the range of brightness levels the device can adjust between.
- **Dynamic Adjustment**: Brightness changes gradually over a configurable duration.
- **Device or Zone Selection**: Apply brightness adjustments to a single device or all dimmable devices within a zone.

---

## How to Use

### 1. Add the Flow Action Card

1. Open the **Flow Editor** in Homey.
2. In the **Then** section, click the **+** to add an action.
3. Choose the **"Adjust Brightness Based on LUX Over Time"** card.

### 2. Configure the Flow Card

After selecting the card, configure it with the following options:

#### a) Select Dimmable Device or Zone
- **Device Selection**: Choose the specific dimmable device you want to adjust. Only devices with the `dim` capability will be shown.
- **Zone Selection**: Select a zone (e.g., "Living Room") if you want to adjust the brightness of all dimmable devices in that zone.

#### b) Set the Minimum and Maximum Brightness
- **Min Brightness**: Define the lowest brightness the device can reach (0% to 100%).
- **Max Brightness**: Set the highest brightness the device can reach (0% to 100%).

#### c) Set the Duration
- Specify the duration (in seconds) for the brightness transition. The range is **0.333 seconds** to **20 seconds**.

#### d) Set the LUX Values
- **LUX Value**: The current ambient LUX value (can be from a LUX sensor).
- **LUX Threshold**: Define the threshold LUX value. When the LUX level exceeds this threshold, the brightness will be reduced.

---

## Example Use Cases

### 1. Brighten Lights as it Gets Dark

1. Create a flow that triggers based on the ambient LUX level.
2. Set the LUX threshold to 200 lux (daytime brightness).
3. Set the brightness to 0% when the LUX value exceeds 200, and gradually increase it as the LUX drops below the threshold.

**Effect**: The lights will automatically dim as it gets darker outside, saving energy during the day.

### 2. Dim Lights When it’s Bright Outside

1. Create a flow that monitors LUX values in a room.
2. Set the LUX threshold to 500 lux.
3. Set the brightness to 50% when the LUX value is below 500, but turn off the lights when it is above.

**Effect**: This will ensure that the lights turn off during bright sunlight and only turn on when needed.
