# Order list: 1 gateway, 2 masters, 4 slaves

Everything to buy for six shutter actuators, shipped to the US: two battery-powered masters, four slaves wired to them, and one gateway.

**About $290 in parts, plus $30-60 for the PCBs.** Shipping, tax and import duty on the parts are extra. Solar charging is optional and not included.

Prices were checked on 2027-01-01. Those marked † came from search results, not the product page, so check them at checkout.

Nothing on this list has been bought or test-fitted yet. To limit the risk, [build one master first](#build-one-master-first).

## PCBs

Upload both zips to [JLCPCB](https://cart.jlcpcb.com/quote) in one order. Settings: 2 layers, 1.6 mm, green, lead-free HASL, everything else default.

| Board | File | Needed | Order |
|---|---|---|---|
| Master | [Blind_SleepyLoRa-V2_2.zip](Master/Blind_SleepyLoRa-V2_2.zip) | 2 | 5 (minimum) |
| Slave | [Blind_SleepyLoRa_Slave-V2_1.zip](Slave/Blind_SleepyLoRa_Slave-V2_1.zip) | 4 | 5 (minimum) |

The $30-60 is an estimate for both boards, delivered. Don't order the older slave `V2.zip`, which needs an extra wire, or the older master `V2_1.zip`, whose button holes don't fit the button below.

## Modules, motors and battery

| Item | Store | Needed | Order | Cost |
|---|---|---|---|---|
| [Heltec Wireless Stick Lite V3](https://heltec.org/project/wireless-stick-lite-v2), **902-928 MHz** (the link says v2, but it is the V3) | Heltec | 3 | 3 | $50.70 |
| [Antenna, TX915-PCB-7505](https://ebyteiot.com/products/ebyte-fpc-pcb-built-in-antenna-433-868-915mhz-2-4-5-8ghz-small-size-reliable-performance-ufl-stable-signal-module-installation) | Ebyte | 3 | 3 | $1.47 |
| [2000 mAh battery, 1.25 mm plug](https://makernova.io/products/makernova-2000mah-rechargeable-battery-with-jst-1-25-connector-for-meshtastic-heltec-lilygo-arduino-and-other-devices) | MakerNova | 2 | 2 | $15.98 |
| [N20 motor](https://chancsmotor.com/product/n20-dc-3v-motor/), **3 V, 30 RPM** | CHANCS | 6 | 6 | $53.40 |
| [DRV8833 motor driver](https://diyables.io/products/drv8833-dual-motor-driver-module-dc-motor-driver-board-presoldered-pins-3v-10v-input) | DIYables | 6 | 2 x 5-pack | $17.98 |
| [Voltage booster, DFR0952](https://www.robotshop.com/products/dfrobot-dc-dc-boost-power-supply-module-5x) | RobotShop | 2 | 1 x 5-pack | $6.21 |
| [ESP32-C3 SuperMini](https://qualityrcparts.com/product/esp32-c3-supermini-development-board-risc-v-160mhz-wifi-4-bluetooth-5-0-le-pre-soldered-headers-for-arduino-5-pack/) | Quality RC Parts | 4 | 1 x 5-pack | $30.99 |
| [MAX3485 RS485 module](https://www.aliexpress.com/item/1005006186051306.html) | AliExpress | 6 | 6 | about $11 (estimate) |
| [Flat 6-wire phone cable, 25 ft](https://www.cablewholesale.com/specs/telephone-cable/8102-66225.htm) | CableWholesale | 4 runs | 1 | $3.27 |

- **Heltec boards:** one for each master and one for the gateway. They often come without pins soldered. That is right for the gateway, but each master needs two 20-pin, 2.54 mm male headers soldered on. Check whether the seller includes them; if not, buy four.
- **RS485 module:** this listing could not be opened to check it. Buy it only if the photo shows EN, VCC, RXD, TXD, GND on one side, GND, A, B on the other, and no screw terminals. The right board is blue and marked "RS485 V2.05". The DIYables "MAX3485" pack has the wrong chip and pins.
- **Cable:** measure the walls first. 25 ft has to cover all four runs.
- **Backup motor:** [Precision Mini Drives](https://precisionminidrives.com/product/miniature-dc-gear-motor-3v-6v-12v-model-nfp-ga12-n20-ce), $10.00 each. Choose 3 V and 30 RPM.

## The gateway

The gateway is the third Heltec board. It links the masters' LoRa radio to your WiFi and Home Assistant. You need one for the whole house, and it uses no custom PCB, motor or battery.

| Item | Where it comes from |
|---|---|
| Heltec board, without pins | 1 of the 3 above |
| LoRa antenna | 1 of the 3 above |
| Printed case | [Gateway case](../3d_prints/Gateway/README.md), two parts, about 50 minutes. Use *Save As Mesh* in Fusion to get them |
| M2 x 8 mm countersunk screw | The M2 screw kit below |
| USB-C cable and 5 V phone charger, 1 A or more | Not priced here; most homes have a spare |

It stays plugged into USB-C all the time. You also need Home Assistant with an MQTT broker.

## DigiKey

| Item | Needed | Order | Cost† |
|---|---|---|---|
| [Slide potentiometer, Bourns PTB0143-2010BPB103](https://www.digikey.com/en/products/detail/bourns-inc/PTB0143-2010BPB103/3534166) | 6 | 6 | $36.48 |
| [4-pin header, B4B-XH-A](https://www.digikey.com/en/products/detail/jst-sales-america-inc/B4B-XH-A/1651047) | 18 | 18 | $3.78 |
| [4-pin housing, XHP-4](https://www.digikey.com/en/products/detail/jst-sales-america-inc/XHP-4/683353) | 14 | 14 | $1.40 |
| [Crimp contact, SXH-001T-P0.6](https://www.digikey.com/product-detail/en/jst-sales-america-inc/SXH-001T-P0.6/455-1135-1-ND/527370) | 44 | 60 | $6.00 |
| [10k resistor, CF14JT10K0](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/CF14JT10K0/1741265) | 26 | 26 | $2.60 |
| [100 nF capacitor, K104K10X7RF5UH5](https://www.digikey.com/en/products/detail/vishay-beyschlag-draloric-bc-components/K104K10X7RF5UH5/2356879) | 20 | 20 | $6.00 |
| [2-pin button, APEM MJTP1250](https://www.digikey.com/en/products/detail/apem-inc/MJTP1250/1798038), for master PCB V2.2 | 2 | 2 | $0.84 |
| **Total** | | | **$57.10** |

The contacts need a crimping tool, such as [the one the project recommends](https://www.aliexpress.com/item/1005005953582688.html).

## Screws and pins

| Item | Store | Needed | Order | Cost† |
|---|---|---|---|---|
| [M1 x 10 mm pins](https://www.walmart.com/ip/Uxcell-50pcs-Dowel-Pins-M1-1mm-x-10mm-304-Stainless-Steel-Cylindrical-Shelf-Support-Peg-Pin-Rod-Fasten-Elements-Metal-Devices-Wood-Furniture-DIY-Inst/16314955552) | Walmart | 12 | 1 x 50 | $8.13 |
| [M2 pins](https://www.ebay.com/itm/184026473988), choose **20 mm** | eBay | 12 | 2 x 10 | $3.98 |
| [M2 countersunk screw kit](https://www.walmart.com/ip/800Pcs-Small-M2-Self-Tapping-Screws-Assortment-Kit-Countersunk-Phillips-Flat-Head-Wood-Screws-M2-4mm-5mm-6mm-8mm-10mm-12mm-16mm-20mm/2651801029) | Walmart | 18 x 5 mm, 1 x 8 mm, 18 x 12 mm, 12 x 16 mm | 1 kit | $10.00 |
| [M2 x 10 pan-head screws with washers](https://www.walmart.com/ip/Uxcell-M2-x-10mm-304-Stainless-Steel-Phillips-Pan-Head-Screws-Nuts-w-Washers-40-Sets/794833641) | Walmart | 6 | 1 x 40 sets | $9.99 |
| [M3 x 6 countersunk hex screws](https://www.ebay.com/itm/M3-x-6mm-Qty-10-DIN-7991-FLAT-HEAD-Cap-Screws-FHCS-Stainless-Steel-A2-70-/121381351049) | eBay | 12 | 2 x 10 | $9.26 |

**For shutters with a front rod:** the [slat clamp](../3d_prints/Slat_clamp/README.md) uses two of the M2 x 12 mm countersunk screws and one M2 x 10 mm pan-head screw with its washer. Six clamps need 12 and 6, which are included above. The 18 x 5 mm screws are only for the original Clamp Styles. Also buy a roll of thin double-sided tape, about 0.1 mm thick. It isn't priced here.

## Optional solar, one set per master

| Item | Order | Cost |
|---|---|---|
| [Soldered 333136 charger](https://azcus.digikey.com/en/products/detail/soldered-electronics/333136/25543963), set to **18 V** (4 in stock†) | 2 | $28.88† |
| [18 V 3.8 W panel, 470 x 60 mm](https://www.tztstore.com/goods/show-8201.html) | 2 | $7.04 |

Wait until a master is working. The leads between the battery, charger and Heltec still need to be worked out.

## Build one master first

The motor's fit in the printed 12-tooth gear is untested, so consider ordering in two steps:

1. **First:** the PCBs, the DigiKey parts, the screws and pins, the driver and booster packs, 2 Heltec boards (one is the gateway), 1 motor, 1 battery, 2 antennas and 1 RS485 module.
2. **Once that shutter works:** everything else.

## Fit notes for assembly

These come from a 3D model of both units. Some module sizes are taken from drawings and photos, so measure the real parts before soldering.

- **Master button:** on PCB V2.2 the 6 x 3.5 mm button clears the Heltec by about 1.7 mm and the RS485 module by about 1.1 mm. It goes on the same side as those modules, and either way round works.
- **Gateway:** leave its Heltec without pins, or it won't fit the printed case.
- **Header pins:** trim them to about 2 mm on the cover side of the PCB, at least on the Heltec and the master's RS485 module.
- **Master capacitors C1 and C2:** they sit on the cover side, so keep them under 6 mm tall.
- **Master cable:** J2 and J3 carry the same signals. J3 has more room for the wires.
- **USB plug:** the cover opening fits a plug body up to about 11.5 mm wide, and 5.5 mm thick on the master or 4.7 mm on the slave. It is easiest to load the firmware before fitting the cover.
- **Arm travel:** in the web portal, set both limits within 88 mm of the fully retracted position. The arm's teeth end at about 90 mm, and beyond that the motor can't pull the arm back.

## Before you power it up

- **Booster:** it may arrive set to 12 V. Leave pads A and B open, and check for 5 V with a meter before connecting it.
- **Battery:** plug wiring isn't standardized, and reversed polarity can destroy the Heltec. Check the plug and the socket with a meter first.
- **Heltec battery switch:** setting GPIO37 low should turn it on. Test this before connecting the motor.
- **Potentiometer:** by measurement the handle sticks out about 1 mm past the arm. Plan to trim about 1.5 mm off the tip.
- **Motor driver and RS485 modules:** they mount on the back of the board, even though their outlines are printed on the front. Match the pin names before soldering.
- **Slaves:** set each slave's number one at a time, before they share a cable.
- **First motor run:** follow the [first motor test](../lib/SleepyLoraCommon/README.md#first-motor-test), ready to cut the power.
- **Several shutters on one master:** they share one booster rated for about 1 A. Stagger their moves until you have tested more than one moving together.
