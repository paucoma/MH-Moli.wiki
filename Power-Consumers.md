## Device Voltage Ranges ##

| Name 	| Description | Low Volts | High Volts |
|-------|-------------|-----------|------------|
| U500.DA0 | Ultrsound Sensor | 12 | 30 |
| PLUG 508 | WIT Power Supply | 19.2 | 28.8 |

## Source Voltage Range ##

  As presented [in the charging] section in normal operation our battery output voltage is within these limits, yet if equalization were to kick in for whatever unknown reason the voltage could reach 32 Vdc.

## Step Down approach ##

We have a basic LM2596 based step-down which has a maximum efficiency of approximately 92%. It has a voltage drop of at least 0.58 V. This is visible when the step-down voltage set is higher than the input voltage.

The LM-2596 states an efficiency approximately following these table values:

| Load (A) | Vout | Vin | Eff | Pout | Pin |
|------|------|-----|-----|------|-----|
|  3  | 20 | 22 | 93% | 60 | 64.5 |
|  3  | 20 | 22.5 | 93.25% | 60 | 64.35 |
|  3  | 20 | 25 | 94% | 60 | 63.8 |
|  3  | 20 | 30 | 94.25% | 60 | 63.6 |

At 23.6 V the battery is approximately 70 % discharged and this is where our controller is going to disconnect the load to protect the battery. So considering that we will have a minimum dropout voltage of 0.58 V we are going to set our system voltage at 23 Vdc output.

  - **Defined** System Voltage : 23 Vdc 



