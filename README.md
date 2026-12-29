# RTL-to-GDSII Workshop 2026

คู่มือปฏิบัติการ Lab 01–15 สำหรับนำ SystemVerilog RTL ไปสู่ GDSII ด้วย LibreLane, Yosys, OpenROAD, OpenSTA และเครื่องมือตรวจสอบทางกายภาพ เส้นทางหลักใช้ IHP SG13G2 ส่วนชุดทดลองที่เตรียมไว้สำหรับ Lab 04 และ 07 ใช้ SKY130A

[เริ่มทำ Lab ทีละขั้น](WORKSHOP_TH.md) สำหรับคำสั่งที่ใช้กับโฟลเดอร์จริง วิธีอ่านผล และจุดตรวจเมื่อรันไม่ผ่าน เริ่มจาก Lab 01–03 หากเพิ่งใช้ LibreLane ครั้งแรก แล้วเลือก Lab ที่ตรงกับขั้นตอนที่ต้องการฝึก

| Lab | คู่มือฉบับเต็ม | ผลที่ต้องตรวจ |
| --- | --- | --- |
| 01 | [Environment Setup](lab01/README.md) | เรียกเครื่องมือได้และผ่าน smoke test |
| 02 | [RTL Simulation](lab02/README.md) | Self-checking testbench ผ่านและมี waveform |
| 03 | [First RTL-to-GDSII](lab03/README.md) | เปิด GDSII และระบุหลักฐาน timing, DRC และ LVS |
| 04 | [LibreLane Configuration](lab04/README.md) | เปรียบเทียบผลเมื่อเปลี่ยน config |
| 05 | [Floorplan and Pin Placement](lab05/README.md) | Pin อยู่ด้านที่กำหนดและไม่ทับกัน |
| 06 | [Synthesis and STA](lab06/README.md) | อ่าน mapped netlist และเปรียบเทียบ slack |
| 07 | [Placement Optimization](lab07/README.md) | ตรวจ legality และเปรียบเทียบ placement |
| 08 | [Clock Tree Synthesis](lab08/README.md) | ตรวจ clock sinks, skew และ setup/hold |
| 09 | [Global and Detailed Routing](lab09/README.md) | ตรวจ overflow, routing DRC และ connectivity |
| 10 | [Physical Verification](lab10/README.md) | ตรวจผล DRC และ LVS ของ run เดียวกัน |
| 11 | [Flow Debugging](lab11/README.md) | ระบุ step ที่ล้มเหลวและทำซ้ำได้ด้วย run tag |
| 12 | [Macro Integration](lab12/README.md) | ตรวจ macro views, placement และ power connectivity |
| 13 | [Hierarchical Design](lab13/README.md) | ตรวจสอง macro และหลักฐาน timing ที่ top level |
| 14 | [LibreLane Python API](lab14/README.md) | ตรวจ State, metrics และผล density sweep |
| 15 | [Full-Chip Design with I/O Pads](lab15/README.md) | ตรวจ pad ring, PDN และผล signoff ของ chip |

สำหรับการเตรียม environment ให้เริ่มที่ [Lab 01 ในคู่มือทีละขั้น](WORKSHOP_TH.md#lab-01) และดู [วิธีเตรียม IHP PDK แบบ manual](install_ihp_pdk.md) เมื่อ Lab ต้องใช้ PDK root ที่ระบุเอง
