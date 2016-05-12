## Charge Stages ##

| Configuration | Absorption Voltage | Float voltage |
|---------------|--------------------|---------------|
| Default | 28.8 | 27.6 |
| [Recomended by Victron](https://www.victronenergy.com.es/upload/documents/Datasheet-GEL-and-AGM-Batteries-EN.pdf) | 28.4 - 29.2 | 27 - 27.6 |
| [AGM Victron 2013](https://www.victronenergy.com/upload/documents/Manual-BlueSolar-MPPT-Charge-Controller-12V-24V-40A-EN_FR_DE_ES.pdf) | 29.2 | 26.8 |
| [BD Battery AGM](http://bdbatteries.com/mcharging_procedures.php) | 28.4-28.8 | 26.4 - 26.6 |
| Max Voltages [Century Batteries](http://www.centurybatteries.com.au/content/documents/battery-talk/issue-2-battery-talk-battery-charging.pdf) | 29.2 - 29.6 | 26.4 - 27.6 |
| [Wikipedia Entry Float Voltage](https://en.wikipedia.org/wiki/Float_voltage) |   | 27.24 |
| **Defined Configuration** | 28.5 | 27 |

  * AGM batteries are not recommended to be Equalized, so equalization will be inhibited.

### Other Resources ###
  - [Rolls Battery, AGM Charging](http://support.rollsbattery.com/support/solutions/articles/4345-agm-charging)
  - [Battery University Article on AGM](http://batteryuniversity.com/learn/article/absorbent_glass_mat_agm)
  - [Mastervolt Charging batteries](http://www.mastervolt.com/news/charging-batteries/)

## Current Limiting ##

[Rolls Battery](http://support.rollsbattery.com/support/solutions/articles/4345-agm-charging) suggests to limit the initial charge current to 25% of the C_{20} rated Amp-Hours capacity of the battery and to have a maximum charge current of 35% of C_{20} Ah. 
[US Battery](http://www.trojanbattery.com/pdf/U.S.%20Battery%20Charge%20Profile%20Full%20%2011-12-13.pdf) recommends to limit the initial charge current to 10% of C_{20} Ah, but these guidelines are for flooded batteries. The AGM batteries can sustain a higher charge current without getting damaged.

Our Battery is 22Ah rated @ C_{20}, our consumption of the battery will be approximately C_{60}.

| % of 22Ah | I_Charge |
|-----------|----------| 
| 10 % | 2.2 A |
| 25 % | 5.5 A |
| 35 % | 7.7 A |

| Configuration | I Charge Max |
|---------------|--------------|
| Default | 15 A |
| Defined | 5 A |

## Charging time ##


## Discharge profile ##

### Peukert’s Law ###

Devised more than a century ago by the battery pioneers Peukert (1897) and Schroder (1894).
Peukert’s Law describes the effect of different discharge values on the capacity of a battery, i.e. that battery capacity is reduced at higher discharge rates. All Mastervolt battery monitors take this equation into account so you will always know the correct status of your batteries.

Peukert’s Law does not apply for Lithium Ion batteries as the connected load will have no effect on the available capacity.

The Peukert formula for battery capacity at a given discharge current is:

    C_p = I^n * t

Where:
  - C_p :  battery capacity available with the given discharge current
  - I : the discharge current level
  - n : the Peukert exponent = (log(T2) - log(T1))/(log(I1)-log(I2))
    + T : Discharge time in hours
    + I1, I2 and T1, T2 can be found by carrying out two discharge tests. This involves draining the battery twice at two different current levels.
      * One high (I1) – 50% of battery capacity, say – and one low (I2) – around 5%. 
      * In each of the tests, the time T1 and T2 that passes before battery voltage has dropped to 10.5 volt is recorded. 
      * Carrying out two discharge tests is not always simple. Often, no large load will be available or there will be no time for a slow discharge test. 

### Constant Current Discharge ###
Add Discharge Graph obtained from [Here](http://www.evdl.org/docs/deka-vrr.pdf)

### Open Circuit Voltage State of Charge ###

| DOD (%) | 1 hr. Rate |8 hr. Rate | 20 hr. Rate | 120 hr. Rate |
|---------|------------|-----------|-------------|--------------|
| 10 | 12.23 | 12.62 | 12.65 | 12.79 |
| 20 | 12.16 | 12.51 | 12.55 | 12.69 |
| 30 | 12.07 | 12.39 | 12.42 | 12.55 |
| 40 | 11.96 | 12.25 | 12.28 | 12.40 |
| 50 | 11.83 | 12.11 | 12.13 | 12.22 |
| 60 | 11.70 | 11.96 | 11.98 | 12.08 |
| 70 | 11.55 | 11.79 | 11.81 | 11.90 |
| 80 | 11.38 | 11.59 | 11.61 | 11.70 |
| 90 | 11.15 | 11.32 | 11.34 | 11.43 |
| 100 | 10.50 | 10.50 | 10.50 | 10.50 |

## Load Management ##

The MPPT Charger has several profiles of load management to protect the battery. One which is quite unclear of the operational behaviour is the Victron "BatteryLife Algorithm". The objective of this algorithm is to reach absorption at least once a week. It does so by seeing if the load consumes more than is available to charge the load disconnection voltage is increased day after day to ensure that absorption is reached approximately once a week. After that it is modulated to maintain this absorption frequency. This could be useful if there exists a load that is not "critical". Since this is not our case we will use a conventional algorithm which extends the operational region and allows a more predictable supply.

| Configuration | Low voltage load disconnect | Low voltage load reconnect |
|---------------|-----------------------------|----------------------------|
| BatteryLife  |  ?  | ?  |
| Convential 1 | 22.2 | 26.2 |
| Convential 2 | 23.6 | 28.0 |

  - **Defined** : Conventional 2




