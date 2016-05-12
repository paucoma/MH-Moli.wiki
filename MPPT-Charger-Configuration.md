## Charge Stages ##

| Configuration | Absorption Voltage | Float voltage |
|---------------|--------------------|---------------|
| Default | 28.8 | 27.6 |
| Recomended by Victron | 28.4 - 29.2 | 27 - 27.6 |
| Defined Configuration | 28.5 | 27.3 |

  * AGM batteries are not recommended to be Equalized, so equalization will be inhibited.

### Resources ###
  - [Victron Batteries](https://www.victronenergy.com.es/upload/documents/Datasheet-GEL-and-AGM-Batteries-EN.pdf)
  - [Rolls Battery, AGM Charging](http://support.rollsbattery.com/support/solutions/articles/4345-agm-charging)
  - [Battery University Article on AGM](http://batteryuniversity.com/learn/article/absorbent_glass_mat_agm)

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

## Discharge profile ##

Add Discharge Graph obtained from [Here](http://www.evdl.org/docs/deka-vrr.pdf)

## Load Management ##

The MPPT Charger has several profiles of load management to protect the battery. One which is quite unclear of the operational behaviour is the Victron "BatteryLife Algorithm". The objective of this algorithm is to reach absorption at least once a week. It does so by seeing if the load consumes more than is available to charge the load disconnection voltage is increased day after day to ensure that absorption is reached approximately once a week. After that it is modulated to maintain this absorption frequency. This could be useful if there exists a load that is not "critical". Since this is not our case we will use a conventional algorithm which extends the operational region and allows a more predictable supply.

| Configuration | Low voltage load disconnect | Low voltage load reconnect |
|---------------|-----------------------------|----------------------------|
| BatteryLife  |  ?  | ?  |
| Convential 1 | 22.2 | 26.2 |
| Convential 2 | 23.6 | 28.0 |

  - **Defined** : Conventional 2





