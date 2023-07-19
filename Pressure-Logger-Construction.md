## Table of Contents

1. [Tutorial Overview](https://github.com/sunny-day-flooding-project/tutorials/wiki/1.-Pressure-Logger-Construction#tutorial-overview) 
2. [Hardware and Equipment](https://github.com/sunny-day-flooding-project/tutorials/wiki/1.-Pressure-Logger-Construction#hardware--equipment)
3. [PVC Housing] 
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
| Proteus Carrier PCB | 1 | 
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
