This feature allows you to make a dimmable light blink in and out smoothly over a defined interval. You can choose the number of blinks, and the light will gradually dim up and down during each blink. After the blinking sequence, the light will return to its original brightness.

---

## Overview

The **"Blink Light with Dimming"** Flow Action Card in Homey allows you to create blinking effects with your dimmable lights. This feature is useful for notifications or visual effects where the light blinks in and out with smooth transitions. You can control both the interval between blinks and the total number of blinks, and the light will return to its original brightness once the blinking completes.

### Key Features

- **Smooth Dimming Blinks**: The light smoothly fades in and out instead of an instant on/off blink.
- **Adjustable Blink Interval**: Control how long the light stays dimmed in and out between blinks.
- **Number of Blinks**: Set the number of times the light will blink before restoring its original brightness.
- **Restore Original State**: The light will return to its original brightness after the blink sequence.

---

## How to Use

### 1. Add the Flow Action Card

1. Open the **Flow Editor** in Homey.
2. In the **Then** section, click the **+** to add an action.
3. Select the **"Blink Light with Dimming"** card.

### 2. Configure the Flow Card

Once the card is added to your flow, configure it with the following options:

#### a) Select Dimmable Device or Zone
- **Device Selection**: Choose the dimmable device you want to blink. Only devices with the `dim` capability will be shown.
- **Zone Selection**: If you want to blink all dimmable lights in a zone (e.g., "Living Room"), select the relevant zone.

#### b) Set Blink Interval
- **Blink Interval**: Define the interval (in seconds) between the dimming in and out of the light. This controls how fast or slow the blink happens.

#### c) Set Number of Blinks
- **Blink Count**: Define the number of times the light should blink before returning to its original brightness. You can set it from 1 to 10 blinks.

---

## Example Use Cases

### 1. Notification Light Blink

1. Create a flow that triggers when someone rings the doorbell.
2. Set the light to blink 3 times with a 1-second interval between each blink.
   
**Effect**: The light will blink three times in a smooth dimming effect when the doorbell rings.

### 2. Blink Light as a Visual Alert

1. Create a flow that triggers when an important message arrives.
2. Set the light to blink 5 times with a 0.5-second interval between each blink.
   
**Effect**: The light will blink quickly as a visual notification.
   