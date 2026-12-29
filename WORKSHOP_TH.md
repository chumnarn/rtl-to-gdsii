# คู่มือทำ Lab 01–15 ทีละขั้น

[กลับหน้าหลักและสารบัญคู่มือฉบับเต็ม](README.md)

ใช้ Bash บน Ubuntu หรือ WSL2 ให้เริ่มแต่ละ Lab จากโฟลเดอร์ repository ที่กำหนดเป็น `WORKSHOP_ROOT` ใน Lab 01 และรันทีละบรรทัด เมื่อคำสั่งผิดพลาด ให้เก็บข้อความ error แรกและตรวจว่าขั้นนั้นสร้างผลลัพธ์ที่ต้องใช้ต่อครบแล้ว ชุดทดลองแต่ละบทมี RTL และ config ของตัวเอง

ก่อนเปรียบเทียบผล ให้บันทึก commit ของ workshop, เวอร์ชัน LibreLane, PDK และ revision, คำสั่ง, run tag หรือชื่อโฟลเดอร์ run และพาธรายงาน ค่า timing และจำนวน violations อาจเปลี่ยนตามเครื่องมือและ PDK ให้ระบุ **ยังไม่ได้ตรวจ** สำหรับขั้นที่ไม่ได้รันหรือหารายงานไม่พบ

## Lab 01

**เตรียม environment และทดสอบ LibreLane**

1. บน WSL2 เปิด Ubuntu แล้วเก็บทั้ง LibreLane และ workshop ใน Linux filesystem เช่น `~/eda` หากยังไม่มี LibreLane ให้ทำส่วนติดตั้ง Nix และ LibreLane ใน [คู่มือ Lab 01](lab01/README.md) เมื่อใช้ Nix ให้รัน `nix-shell` จาก checkout ของ LibreLane
2. จาก environment ที่เปิดใช้งานแล้ว ให้ตรวจเครื่องมือและดาวน์โหลด workshop คำสั่ง `git clone` ใช้ครั้งแรก หากมี checkout อยู่แล้ว ให้ตั้ง `WORKSHOP_ROOT` เป็นพาธของ checkout นั้น

   ```bash
   mkdir -p "$HOME/eda"
   git clone https://github.com/chumnarn/rtl-to-gdsii.git "$HOME/eda/rtl-to-gdsii"
   export WORKSHOP_ROOT="$HOME/eda/rtl-to-gdsii"
   cd "$WORKSHOP_ROOT"
   git rev-parse HEAD
   command -v librelane verilator iverilog yosys openroad klayout python3 make
   librelane --version
   librelane --smoke-test
   ```

3. ตรวจว่า smoke test จบด้วย exit code 0 แล้วใช้ `make check-tools` ใน Lab 02 และ `make tools` ใน Lab 03 ตรวจ dependency ของแต่ละบท หากตั้ง `PDK_ROOT` เอง ให้ชี้ไปยัง parent directory ของ `ihp-sg13g2` และตรวจว่ามี `ihp-sg13g2/libs.tech/librelane/config.tcl` การผ่าน smoke test เพียงอย่างเดียวยังต้องตามด้วยการโหลด config SG13G2 ใน Lab 03 เพื่อยืนยัน PDK ของ workshop

## Lab 02

**ยืนยันพฤติกรรม counter ก่อน synthesis**

1. เปิด `rtl/counter.sv` และ testbench ใน `tb/` อ่านว่า reset มีผลเมื่อใด และ count เปลี่ยนที่ clock edge ใด
2. ตรวจเครื่องมือ ทำ lint และรัน self-checking simulation ตามลำดับ

   ```bash
   cd "$WORKSHOP_ROOT/lab02/lab02_counter_rtl"
   make check-tools
   make lint
   make sim
   ```

3. ตรวจ `LAB RESULT ... PASS` ใน `logs/simulation.log` และไฟล์ `waves/counter.fst` หากมี GUI ให้ใช้ `make wave` แล้วตรวจ reset และช่วง `FE → FF → 00` หากผลผิด ให้เริ่มจาก cycle แรกที่ค่าจริงต่างจาก expected ใน log

## Lab 03

**สร้างและตรวจ GDSII แรกบน IHP SG13G2**

1. เข้าโฟลเดอร์ชุด SG13G2 อ่าน `config.yaml` แล้วเทียบ `DESIGN_NAME`, `VERILOG_FILES` และ `CLOCK_PORT` กับ RTL
2. ตรวจ environment และ RTL แยกจาก physical flow

   ```bash
   cd "$WORKSHOP_ROOT/lab03/lab3_ihp_sg13g2_rtl_to_gdsii"
   make tools
   make lint
   make sim
   make check-config
   make pnr
   make reports
   ```

3. บันทึกพาธ run ที่เพิ่งได้ ตรวจ final GDS และผล setup/hold, DRC และ LVS ที่เกิดใน run นั้น ใช้ `make klayout` เปิดผล run ล่าสุดใน GUI ถ้าผลยังไม่ถึง signoff ให้เปิด log ของ step แรกที่ล้มเหลวก่อนตรวจรายงานขั้นถัดไป

## Lab 04

**เปลี่ยน config และวัดผลบน SKY130A**

1. เปิด `config.yaml` ดู `FP_SIZING`, `FP_CORE_UTIL` และ `PL_TARGET_DENSITY_PCT` แล้วรัน baseline
2. จดพาธ baseline ก่อนทดลองเปลี่ยนค่า ตัวอย่างนี้คัดลอก config ในโฟลเดอร์เดิมเพื่อให้พาธ `dir::` ยังชี้ไปยังไฟล์เดิม เปลี่ยนเฉพาะ placement target density จาก 50 เป็น 60

   ```bash
   cd "$WORKSHOP_ROOT/lab04/lab4_librelane_configuration"
   make check
   make run PDK=sky130A
   sed 's/^PL_TARGET_DENSITY_PCT: 50$/PL_TARGET_DENSITY_PCT: 60/' config.yaml > config_density_trial.yaml
   diff -u config.yaml config_density_trial.yaml
   make run PDK=sky130A CONFIG=config_density_trial.yaml
   make summary
   ```

3. `diff` ควรแสดงเฉพาะบรรทัด density ที่เปลี่ยนและคืนสถานะ 1 ตามปกติ ใช้ `reports/run_summary.csv` และรายงานราย run เปรียบเทียบ area, slack และ congestion ที่มีข้อมูล ค่า target density คือค่าตั้งของ placer ส่วน utilization คือสัดส่วนพื้นที่เซลล์ต่อพื้นที่ core

## Lab 05

**กำหนดขอบเขต die/core และตรวจตำแหน่ง pins**

1. เทียบพอร์ต RTL กับ `constraints/pin_order.cfg` และสังเกตการ escape วงเล็บเหลี่ยมของ bus เช่น `data_i\[0\]` ตรวจ die/core จาก `config.yaml`
2. ตรวจ config, pin patterns และ RTL แล้วรันถึง custom I/O placement

   ```bash
   cd "$WORKSHOP_ROOT/lab05/lab5_floorplan_pin_placement"
   make check-tools
   make check
   make floorplan
   make results
   ```

3. เปิดผลด้วย `make gui` ทันทีหากมี GUI ตรวจขนาดใน design database และเทียบ pins ทั้งสี่ด้านกับไฟล์กำหนดลำดับ หาก pin หาย ให้ตรวจชื่อและ regex ทีละบิตก่อนเพิ่มขนาด die

## Lab 06

**อ่าน synthesis และ STA ก่อน placement บน SG13G2**

1. เปิด config และ SDC คู่ 10 ns กับ 5 ns ตรวจว่าแต่ละ run ใช้ clock period และ constraint ชุดที่ตรงกัน
2. รันสองเงื่อนไขและสร้างรายงานแยกตาม tag

   ```bash
   cd "$WORKSHOP_ROOT/lab06/lab6_synthesis_sta_ihp_sg13g2"
   make check
   make lint
   make sim
   make sta
   make reports
   make sta-5ns
   make reports RUN_TAG=lab6_ihp_5ns
   ```

3. ตรวจ `reports/lab6_ihp_summary.md` กับ `reports/lab6_ihp_5ns_summary.md` แล้วเปิด timing report ต้นทาง หา startpoint, endpoint, corner, arrival time, required time และ slack เปรียบเทียบ setup/hold ใน corner เดียวกัน ค่า slack ติดลบคือ violation และผล pre-PnR ใช้ประเมิน timing เบื้องต้น

## Lab 07

**ทดลอง placement บน SKY130A**

1. อ่าน `config.yaml` และ `scripts/run_low_density.sh` สังเกตว่าการทดลอง low density เปลี่ยนทั้ง core utilization และ placement target density
2. รัน baseline และ low-density scenario จนจบ Detailed Placement

   ```bash
   cd "$WORKSHOP_ROOT/lab07/lab7_placement"
   bash scripts/run_baseline.sh
   bash scripts/run_low_density.sh
   find runs/lab7_baseline runs/lab7_low_density -iname '*placement*'
   ```

3. ตรวจ log ของ Global/Detailed Placement และ ODB ของแต่ละ run ว่าเซลล์ถูกวางครบและไม่มีการวางผิดกฎ เปรียบเทียบ floorplan, HPWL และ timing เมื่อมีรายงาน หากต้องการสรุปผลจาก density เพียงตัวเดียว ให้ทำ run เพิ่มโดยคง utilization เดิม

## Lab 08

**สร้าง Clock Tree และวัด skew**

1. ตรวจ tools และ RTL ก่อนเข้า physical flow เปรียบเทียบ `config_baseline.yaml` กับ `config.yaml` หากต้องการทดลอง tuning
2. ติดตั้งหรือเปิดใช้ PDK ที่ Makefile ระบุ แล้วตรวจ clock buffer ที่มีจริงในไลบรารีก่อนรัน baseline

   ```bash
   cd "$WORKSHOP_ROOT/lab08/lab8_cts_ihp_sg13g2"
   make check
   make sim
   make pdk-info
   make clock-cells
   make run-baseline
   make summary
   make artifacts
   ```

3. ในรายงาน CTS ให้ระบุ clock source, จำนวน sinks, buffer ที่เพิ่ม และหน่วยของ skew เปรียบเทียบ timing ก่อนและหลัง CTS โดยดู corner และชนิดการวิเคราะห์เดียวกัน หากเครื่องมือแจ้งไม่พบ clock buffer ให้ตรวจชื่อ cell ใน PDK ที่ run ใช้จริงก่อนแก้ config

## Lab 09

**ติดตาม Global Routing และ Detailed Routing แยกกัน**

1. ทำ lint/simulation แล้วรัน Global Routing ตรวจ congestion ก่อนเริ่ม Detailed Routing
2. สร้างสอง run ด้วย target แยกกัน และบันทึก report ของทั้งคู่

   ```bash
   cd "$WORKSHOP_ROOT/lab09/lab09_global_detailed_routing_ihp_sg13g2"
   make check
   make lint
   make sim
   make grt
   make reports
   make drt
   make reports
   make metrics
   ```

3. จาก `runs/lab09-ihp-routing-grt` บันทึก overflow ส่วน `runs/lab09-ihp-routing-drt` ให้บันทึก routing DRC และตรวจ routed database หากพบ unknown layer ให้เทียบชื่อ layer กับ technology LEF ของ SG13G2 ที่ใช้อยู่ เมื่อจะตรวจ extraction, timing หรือ physical signoff ให้รัน `make run` และตรวจรายงานส่วนที่เกี่ยวข้อง

## Lab 10

**ตรวจ DRC และ LVS จากผล run เดียวกัน**

1. ตรวจ config และ simulation ก่อนสร้าง GDS ด้วย full flow
2. หาไฟล์รายงาน สรุปผล แล้วใช้ strict check

   ```bash
   cd "$WORKSHOP_ROOT/lab10/lab10_physical_verification_ihp_sg13g2"
   make env
   make check
   make lint
   make sim
   make run
   make reports
   make pv-summary
   make pv-check
   ```

3. ระบุ deck ที่ใช้ รวบรวมจำนวน DRC violations และข้อความสรุป LVS เปิด GDS ด้วย `make open-gds` หาก DRC ผิด ให้จด rule/layer/ตำแหน่ง หาก LVS mismatch ให้เริ่มจาก net หรือ pin แรกที่ต่างและตรวจการเชื่อมต่อ power nets ด้วย

## Lab 11

**ฝึกหยุด flow และหาต้นเหตุจาก log**

1. ตรวจ PDK และ config สร้าง baseline ที่หยุดหลัง synthesis เพื่อดู state และ resolved config
2. รัน deliberate failure แยกจาก baseline และตรวจ error ของ tag นั้น

   ```bash
   cd "$WORKSHOP_ROOT/lab11/lab11_ihp_sg13g2"
   make env
   make clone-pdk
   make validate
   make synthesis-only
   make inspect RUN_TAG=synthesis_only
   make bad-clock
   make errors RUN_TAG=bad_clock
   ```

3. คาดว่า `make bad-clock` จะล้มเหลว ให้เทียบ `CLOCK_PORT` กับ RTL และบันทึก step ที่ตรวจพบ หากจะทดลอง `--skip` ให้ตรวจ Step ID จาก `librelane --flow Classic --pdk ihp-sg13g2 --list-steps config.yaml` ของรุ่นที่ใช้งาน ผลของ run ที่ข้าม DRC ใช้ประกอบการ debug แล้วรันตรวจ DRC ใหม่สำหรับ signoff

## Lab 12

**นำ Hard Macro หนึ่งตัวไปประกอบที่ top level**

1. ตรวจ PDK root ของ Makefile ด้วย `make help` และ `make check` หากยังไม่มี PDK ตามที่โครงการระบุ ให้ใช้ `make clone-pdk` หรือส่ง `PDK_ROOT=/พาธจริง` ให้ทุก target ที่ใช้ PDK
2. สร้าง macro ก่อน เก็บ views แล้วจึงรัน top เรียกแต่ละ target ตามลำดับ

   ```bash
   cd "$WORKSHOP_ROOT/lab12/lab12_macro_integration_ihp_sg13g2"
   make check
   make macro
   make collect
   make top
   make summary
   ```

3. ตรวจว่า macro master ตรงกันใน LEF/GDS/netlist และ instance ใน `top/config.yaml` ตรงกับ RTL เปิด top GDS จาก `top/final` ตรวจ macro placement และตรวจ PDN ว่า macro power pins เชื่อมต่อ หาก LibreLane แจ้งว่า `--run-tag` ใช้เปิด GUI ไม่ได้ในรุ่นนั้น ให้เปิดไฟล์ GDS ของ run ที่ต้องการจาก KLayout โดยตรง

## Lab 13

**สร้างสอง macros และตรวจ hierarchical timing**

1. รัน simulation ของระบบรวมก่อน จากนั้น harden counter และ accumulator แยกกัน
2. เก็บ views และรัน top level เมื่อทั้งสอง macro พร้อม

   ```bash
   cd "$WORKSHOP_ROOT/lab13/lab13_hierarchical_ihp_sg13g2"
   make check
   make sim
   make counter
   make accumulator
   make collect
   make check-macros
   make top
   ```

3. ตรวจ LEF/GDS/Verilog header และตำแหน่งของทั้งสอง instances ก่อนเรียก `make top-sta` ให้ตรวจว่า gate-level netlist และ SPEF ของทั้งสอง macro มีจริงและตรงกับ path/corner ใน `top/config_hier_sta.yaml` หากขาด view ของ accumulator ให้ตามกลับไปที่ run ของบล็อกนั้นและเก็บหลักฐานแยกจากความสำเร็จของ top integration

## Lab 14

**ใช้ Python API ทำ synthesis, export State และ sweep**

1. ใช้ Python จาก environment เดียวกับ LibreLane ตรวจ import และ flow ที่ลงทะเบียน
2. ตรวจ config และเริ่มจาก synthesis ก่อนรันงานที่ใช้เวลานานขึ้น

   ```bash
   cd "$WORKSHOP_ROOT/lab14/lab14_librelane_python_api"
   make check
   make flows
   mkdir -p reports
   make steps
   make validate
   make synth
   make state
   make sweep
   make compare
   ```

3. เปิด `reports/parameter_sweep.csv` ตรวจ status ของ density 30, 35 และ 40 ทีละแถว แล้วเทียบ design area และ timing metrics ในแถวที่มีหลักฐานครบ หาก import ล้มเหลว ให้ตรวจ `command -v python3` เทียบกับ environment ที่รัน CLI หาก CSV มี FAIL ให้ตาม error และ run directory ในแถวนั้น

## Lab 15

**ประกอบ I/O pads และตรวจ full-chip signoff บน SG13G2**

1. ตรวจ `PDK_ROOT` และดู `src/chip_top.sv`, `constraints/chip_top.sdc` กับ `config.yaml` เทียบ clock pad, pin mapping และรายการ `PAD_NORTH`, `PAD_SOUTH`, `PAD_EAST`, `PAD_WEST` กับ instance จริง ก่อนเริ่ม flow ให้เตรียม bondpad GDS แล้วตรวจ preflight
2. แยกตรวจ synthesis, floorplan และ pad ring หากขั้นใดผิดให้ตรวจ log ของ run นั้นก่อนเดินต่อ

   ```bash
   cd "$WORKSHOP_ROOT/lab15/lab15_ihp_sg13g2_fullchip"
   make prepare
   make preflight
   make lint
   make synth
   make floorplan
   make padring
   ```

3. เปิด pad ring ใน OpenROAD ด้วย `make openroad` ทันทีหลัง `make padring` หากมี GUI ตรวจลำดับและจำนวน pad แต่ละด้าน ตำแหน่ง core และการต่อ power domains ทั้ง core และ I/O หาก pad ล้นด้านใดด้านหนึ่ง ให้ตรวจจำนวน ขนาด และพื้นที่ด้านนั้น หากแจ้งหา IOVDD ไม่พบ ให้เทียบชื่อจาก wrapper, pad model และ power nets ใน config
4. เมื่อ pad ring ผ่าน ให้รัน full Chip Flow แล้วตรวจ PDN, CTS, routing, timing, DRC และ LVS จาก run สุดท้าย

   ```bash
   make run
   make reports
   make klayout
   ```

   ใช้ `make klayout` เมื่อมี GUI เก็บ final GDS, ภาพ pad ring และพาธรายงาน timing/physical verification โดยระบุผล setup และ hold แยกกัน พร้อมผล DRC/LVS ที่ยืนยันได้จาก run เดียวกัน
