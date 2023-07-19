## Table of Contents

1. [Tutorial Overview](https://github.com/sunny-day-flooding-project/tutorials/wiki/1.-Pressure-Logger-Construction#tutorial-overview) 
2. [Hardware and Equipment](https://github.com/sunny-day-flooding-project/tutorials/wiki/1.-Pressure-Logger-Construction#hardware--equipment)
3. [PVC Housing](https://github.com/sunny-day-flooding-project/tutorials_v2/wiki/Pressure-Logger-Construction#pvc-housing) 
4. [Building Electronics Carrier]
5. [Electronics Carrier] 
6. [Final Pressure Logger Assembly] 

## Tutorial Overview 

The Pressure Logger is the part of the Sunny Day Flood Sensor (SuDS) that is installed in the storm drain. The key components include the pressure transducer, the OpenLog Artemis (OLA) and Bluetooth Low Energy board (BLE) which work together to send data to the Communications Gateway. All electronics and batteries are secured in PVC housing that is waterproof. 

<img width="400" alt="Fully built pressure logger" src="

_Fully built pressure logger_ 

## Hardware & Equipment
### Hardware List 
| Name | Amount Required | Picture | 
| :--- | :--- | :--- |
| Open Log Artemis | 1 | <img width="100" src="https://cdn.sparkfun.com//assets/parts/1/5/7/5/3/16832-SparkFun_OpenLog_Artemis-01.jpg"> |
| Proteus Carrier PCB | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/ccf0b3cf-22e7-412b-918c-59e682d75c5f">
| Bluefruit LE UART Friend | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/3f5b3c45-ab1f-4ab6-a9ed-96b42650f222"> |
| 4-40 Nylon Insert Lock Nuts | 9 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/12d8d7b1-fb51-4f83-852a-e2886d74db44"> | 
| 4-40 X 7/16" Pan Head Screw | 5 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/aa5f96e0-d9c4-4812-b9f0-9e14d5f9e71b"> |
| 4-40 X 3/16" Nylon Screw | 3 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/d4267a37-cd01-435e-a9e9-476fb24291f5"> | 
| 4-40 X 3/8" Flat Head Screw | 4 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/80f13cdd-7a28-4c75-b98e-ee06883ec102"> | 
| 4-40 X 1/2" Pan Head Screw | 2 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/891abdf0-fc51-4685-af7b-d8579d9d44ff"> |
| Battery Holder | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/6925bf10-ce36-40ae-890b-ae829ad9785c"> |
| Lower Guide Ring | 1 | |
| Retaining Block (3D Printed) | 1 | | 
| Stainless Steel Mounting Ring | 1 | |
| 6-32 X 2 1/4" Pan Head Screw| 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/925ae622-b472-407f-9389-d946fa36f937"> | 
| Blue Robotics Vent and Plug | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/ad800e31-55eb-41e8-b4a0-29f97c50c663"> |
| 4-40 Nylon Hex Nut | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/9a88778c-8c78-4fec-846f-9969f8251f62"> |
| D-cell Alkaline Batteries | 3 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/6da6c5fc-736e-4719-93db-c83df2d7c572"> | 
| 2" Schedule 40 Adapter Socket X 2 NPT male | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/a74761c1-e202-4213-8131-56d24d26610a"> |
| 2" Schedule 40 PVC Pipe (cut to 9.5") | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/969c0364-45f9-4a94-83a6-812dcc57d17c"> |
| PVC Straight Reducer 2" Female to 3/4" Female | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/c7015fdd-f3e0-43cb-9595-b64baef7bd5f"> |
| 2" PVC Cap | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/c6bd91c3-c728-4a19-b21d-2c498cc27441"> | 
| Inline Tee Adapter 2" Socket X 2 NPT | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/dbeb0bf0-6c00-4862-aa98-a9f720d3f963"> |
| Blue Robotics Vacuum Plug Attachment | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/b3947474-82dc-42d0-a1de-2d1d6dc7b823"> | 
| 4-40 3/16" Nylon Spacer | 2 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/138a2c0b-d645-428a-a46a-d70dfb13601e"> | 
| Non-Hardening Thread Sealant | To be applied to pipe threads of adapter socket | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/225d50ed-11ed-4f06-b55f-2a88606fb359"> | 
| Pressure Sensor Connector 4-pin Microfit | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/de55a74a-f084-44fe-99c8-a228e17616e0"> |
| Battery Connector 2-pin Microfit | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/c3e5622e-4c78-42cf-b6bd-47530ade3079"> | 
| Connector Contacts | 6 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/d435181b-ebc4-4b9d-b8df-6b49151bab71"> | 
| Mounting Plate (1/8" 5052 Aluminum Stock Laser Cut | 1 |
| m2.5 X 5mm Nylon Hex Standoff | 2 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/3fc8ffd9-ac3d-4fdc-a054-0e7d4f7607e8"> | 
| m2.5 Nylon Hex Nut | 2 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/3a64ab2a-1765-4122-b314-6975319acf5f"> | 
| m2.5 X 5mm Nylon Screw | 2 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/26e35377-303d-47aa-9b24-306f50725fb2"> | 
| 4-40 x 1/2" Nylon Screw | 2 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/ee50646e-fc61-44af-b571-12842fd7e694"> | 
| PVC Pipe Primer | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/ac77a2ef-1c10-4105-b061-1b3e4dc67545"> | 
| PVC Pipe Cement | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/fdc5c2a5-d73a-43f6-ab56-13509e077216"> | 
| Internal Retaining Ring for 14mm I.D. | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/09a5f6e9-3ecc-4ff0-bd76-4d92b8fe8a11"> |
| Sintered Stainless Steel Filter-10 Micron | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/d3aae606-c572-484f-a0cc-2d9f7ec8eff8"> | 
| Pressure Sensor Housing | 1 | 
| Miniature Altimeter Module | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/098fe9e0-150a-41cc-8afa-17bf9e4f18b9"> | 
| Pressure Sensor Breakout PCB (see separate list under Carrier PCB and Pressure Components) | 1 |
| 3/4" Schedule 40 PVC Pipe (cut to 24") | 1 | 
| 2-TON Structural Epoxy | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/b125910d-5c22-440f-b5b0-eac6ed7b3b4f"> | 
| Chemplex 710 Silicon Compound | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/92f5a23f-af3e-47f0-ad41-39c2432a1aa1"> |
| 3M Scotch-Weld Acrylic Adhesive | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/cee65f9e-4721-4d6b-9071-ff957897ab38"> | 

### Carrier PCB and Pressure Components List
| Name | Amount Required | Picture | 
| :--- | :--- | :--- |
| Miniature Altimeter and Diving Module | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/23c227f1-59c9-415d-a860-ae22f5380ade"> |
| Diode Schottky 15V 1A Powermite | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/edfac8af-526d-4224-bd72-a2c7544736a7">|
| TVS Diode 3.3VWM 10.3 VC DO21 4AA | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/a58cdae1-b626-44ea-ad79-cd19370572f7"> |
| 0.1 uF Ceramic Capacitor | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/ad8b63b3-ee1d-4945-afe6-93202705558a"> | 
| RES 10K OHM 1% 1/8w 0603 | 2 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/cda64458-d3cf-48dd-b1ee-cd605e26137d"> | 
| 12C Clock Line, 22 Ga White | 1 | < 
| 12C Data Line, 22 Ga Gray | 1 | < 
| Ground, 22 Ga Black | 1 | < 
| 3.3VDC, 22 Ga Red | 1 | < 
| 10uF CER CAP 0805 | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/03a7d93c-227f-43fc-8e8d-ffc7177ecc04"> | 
| 0.1 uF CER CAP 0805 | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/7f0a1b1c-4558-4850-8349-27e5a7a5a779"> | 
| 10k OHM Resistor 0805 | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/036f56d5-7237-477a-81c3-15915d22870d"> | 
| 470k OHM Resistor 0805 | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/8b880725-1a3b-4154-a535-b2dc94defd88"> | 
| 1M OHM Resistor 0603 | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/7296c1cd-b8f4-4e44-a0c7-04242871444c"> |
| N-CH MOSFET 60V SOT23 | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/4728e986-91c8-42c6-ab99-25a2fac217da"> |
| MOSFET BVDSS: 8V-24V SOT23 | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/a50e589d-3134-4262-885b-f5bb7a5c1d0e"> | 
| Right Angle 2POS Header | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/ecdede53-fe12-4da9-a38e-6a2490efee99"> | 
| JST SH 4-Pin R/A Connector | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/c5c730fc-60a4-4745-a589-1b9bbff727e9"> | 
| Right Angle 4POS Header | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/bc9b015e-2b14-4cae-9c05-4cb1434c9c86"> | 
| Stemma QT QWIIC JST | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/7df7d638-4f7b-4453-91fe-a8f5b6bf699f"> | 
| Sockets for Artemis and Bluefruit Modules | 1 | <img width="100" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/e7281935-615c-4c81-b23f-b321ffa5dbdf"> | 


### Equipment List 
* Ratcheting PVC cutter
* Measuring tool
* X-acto knife
* Voltmeter
* Soldering iron
* Solder Sucker
* DuPont Connector Crimper
* Screwdriver
* Wire stripper
* Extractor Tool
* Snap Ring Pliers
## PVC Housing
* Starting with the top part of the pressure logger, clean the following pieces with a degreaser:
    * 2” PVC Cap (2)
    * Inline Tee Adapter 2" Socket x 2 NPT
    * Note: once items have been cleaned, do not push in the end caps as they will become stuck in the adapter
* Construct the PVC Cap with the vent and plug: 
    * Drill a 10.2mm through hole in the PVC cap
    * Insert and glue in the vent and plug with the blue cap facing outwards
    * Use the 2 ton epoxy to glue the vent on top of the PVC cap
      
<img width="300" alt="Vent and plug orientation on PVC cap" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/87c4847a-30e9-4418-9dd2-137983b93ad8">

_Vent and Plug orientation on PVC Cap_

* Attach both 2" PVC Caps to the Inline Tee 2" Adapter Socket x 2 NPT
    * Note: when attaching any of the PVC parts together, use the PVC primer first followed by the PVC cement around whichever regions of each PVC part will be touching each other. 
    * Gently insert a PVC cap into the adapter to determine which end is less tight around the end cap
    * Attach the PVC cap without the vent and plug into the end of the adapter that is tighter by pushing the end cap in while twisting slightly. The top of the end cap should be flush with the edge of the adapter.
    * Attach the PVC cap with the with the vent and plug to the less tight end of the adapter.

<img width="300" alt="Inline Tee Adapter with PVC Caps" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/9a9d731b-a89a-46d4-987c-b777f8142127">

_Inline Tee Adapter with PVC Caps_

* Next, start construction on PVC for battery holder and carrier board by cleaning the following parts with a degreaser:
    * 2" Schedule 40 Adapter Socket x 2 NPT Male
    * 2" Schedule 40 PVC Pipe (cut to 9.5" using PVC cutter)
* Also will need the stainless steel mounting ring, 3M Scotch-Weld Acrylic Adhesive, and a long Q-tip.
* Take the 2" Schedule 40 Adapter Socket x 2 NPT Male and rest it so the pipe threads are facing downwards.
* Using a long Q-tip, gently apply the 3M Acrylic Adhesive to the inner edge of the adapter socket.
* Gently attach the stainless steel mounting ring to the inner edge of the adapter socket.

<img width="300" alt="Mounting ring inside adapter socket" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/75e69921-81cc-46a7-b2d3-44261cad6d1c"> 

_Mounting ring inside adapter socket_ 

* Attach the adapter socket to the cut 2" Schedule 40 PVC Pipe with the threaded end of the adapter socket facing away from the PVC pipe

<img width="300" alt="Adapter socket to PVC pipe" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/f1979040-277f-4fb8-81e2-30c6376c8b3d">

_Adapter socket to PVC pipe_

* Then, prepare for construction on PVC for the pressure logger:
* Clean the following with degreaser:
    * 3/4" Schedule 40 PVC Pipe (cut to 24")
    * PVC Straight Reducer 2" Female to 3/4" Female

* All major segments of the PVC housing should not be glued together until the carrier board, battery housing, and pressure logger are ready to be installed in the housing. Before continuing with PVC assembly, the carrier board, battery housing, and pressure logger should be constructed.

* Prior to screwing the carrier board into the mounting ring, ensure all proper connector pins have been put into place.

<img width="300" alt="Connector pins in place" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/e83449e9-604e-459a-9349-0ac4270dae5f"> 

* Before continuing PVC assembly, the connector from the pressure logger should have been threaded first through the PVC straight reducer 2" female to ¾" female and then the 24" Schedule 40 PVC pipe
  
* Using a 6-32 x 2 1/4" pan head screw and a 4-40 Nylon Hex Nut, screw the pan head screw into the retaining block on the bottom of the mounting plate and through the stainless steel mounting ring.
      
<img width="300" alt="Orientation of carrier board in PVC and mounting plate location" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/e6a37301-dd09-4d34-80d9-f34207d69e76">

_Orientation of carrier board in PVC and retaining block hole_

* Prepare to assemble to pressure sensor stack and attach to 3/4" Schedule 40 PVC Pipe
     * Ensure that the pressure sensor has been appropriately attached to the pressure sensor breakout PCB
     * Place the sensor into the 3D printed pressure sensor housing, and use the 3M Scotch-Weld Acrylic Adhesive to position the pressure sensor in the housing
     * Place a small amount of the Chemplex 710 Silicon Compound between the pressure sensor and sintered filter. Be careful not to put too much of the Chemplex compound or there could be static pressure on the sensor. This might lead to incorrect readings. If too much Chemplex is applied, take the wood end of the long cotton swabs and remove some of the excess Chemplex.
     * Note: Do not touch the white gel in the sensor.
     * Apply the sintered filter to the inside of the pressure sensor housing, leaving a small gap between the filter and the applied Chemplex.
     * Install the snap ring on top of the filter using the snap ring pliers.
     * Pot the pressure sensor and breakout PCB from the back side of the housing using the 2-TON Structural Epoxy.
 
<img width="300" alt="Pressure sensor potting" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/8610b641-cfae-4433-98ce-a557b86ddabf"> 

_Epoxy potting in back side of the pressure sensor housing_ 

* Thread the wiring from the bottom of the pressure sensor breakout PCB through the clean 3/4" Schedule 40 PVC Pipe so the pressure sensor connector 4-pin microfit is hanging out of one end and the pressure sensor housing is outside the other end.
* As stated above, the wiring should also be threaded through the PVC straight reducer 2" female to 3/4" female. Complete this step if you have not already done so. 
* Using the 3M Scotch-Weld Acrylic Adhesive, glue the assembled pressure sensor stack to the end of 3/4" PVC pipe. 

<img width="300" alt="Pressure sensor in housing and filter and snap ring orientation" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/8712e307-5c2a-455f-aa93-75fe116a2138"> 

_Pressure sensor housing in PVC and orientation of filter and snap ring_ 

Once the assembled pressure sensor stack has been glued into 3/4" Schedule 40 PVC, prepare to glue the 9.5" schedule 40 PVC to the inline tee adapter, and the 24" schedule 40 PVC to the 9.5" schedule 40 PVC. 

* Ensure that the carrier board has been screwed into the retaining block and into the mounting ring within the 9.5" PVC, and gather the assembled inline tee adapter, PVC primer, and PVC cement. Using the primer, coat the outside of the PVC threading on the PVC with the carrier board inside as well as the inside of the inline adapter tee end without the PVC caps. After the primer has been applied, apply the cement in the same way the primer was applied.
* Apply non-hardening thread sealant for plastics to the pipe threads to ensure a proper seal.
* Push and slightly twist the 9.5" PVC into the inline adapter until both PVC parts are secured together.
* Then, using a shop towel and degreaser, clean the PVC straight reducer 2" female to ¾" female.
* Using the PVC primer and cement, glue the PVC straight reducer to the end of the 9.5" PVC segment.
* After attaching the PVC straight reducer, use the primer and cement to attach the 24" Schedule 40 PVC to the other end of the PVC straight reducer.

<img width="300" alt="PVC segment attachments" src="https://github.com/sunny-day-flooding-project/tutorials_v2/assets/133719453/e5ac37b4-289e-4995-bce6-febcd71b6287"> 

_PVC Housing Assembly_ 

All PVC elements should be connected into one singular pressure sensor housing and the unit should now be ready for deployment. 


