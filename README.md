# Battery Charger with LED Indicator

Student: N Zungu - 22406915

## What it does

This circuit charges a battery and shows the charging status with LEDs. No microcontroller, no code - pure analogue electronics.

- Green LED: Battery is charging. When the battery is connected and current is flowing into it, the green LED turns on.
- Red LED: Battery is not charging. When there is no battery, or the battery is full, or the battery is not connected properly, the red LED turns on.

## How it works

The 5V power supply gives power to the charger circuit. The circuit sends current into the battery. When current is flowing, the green LED turns on. When no current is flowing, the red LED turns on.

## Testing

Tested with a RIGOL DP711 power supply:

- Battery connected: 5.00V, 0.38A, 1.88W - Green LED ON - Charging
- No battery: 0.09W - Red LED ON - Not charging

## Construction

- Built on veroboard / stripboard
- Battery holder for 18650 / AA battery
- Green and Red LEDs for status
- Op-amp / comparator circuit to detect charging current
- Potentiometer to set the charging threshold

## Parts used

- Battery holder
- Green LED
- Red LED
- Op-amp IC
- Resistors, potentiometer, capacitors
- 5V DC power supply

## What I learned

- How a battery charger works
- How to detect if current is flowing or not
- How to use LEDs to show circuit status
- How to build and test a circuit on veroboard
