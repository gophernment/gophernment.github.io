---
title: "OSPF: router คุยกันเองด้วยแผนที่เดียวกัน — link-state, Dijkstra และวันที่ลิงก์ขาด (ตอนที่ 18)"
date: 2026-12-01
tags: [network, ospf, routing, dijkstra, link-state, golang, linux]
description: "ตอนที่แล้วเราเขียน static route ด้วยมือทีละเส้น และมันไม่รู้ตัวเลยตอนลิงก์ขาด — บทนี้คือคำตอบของปัญหานั้น: OSPF ที่ให้ router แลกเปลี่ยนแผนที่ของ network กันเอง หาเส้นทางสั้นสุดด้วย Dijkstra และแบ่ง network เป็น area เพื่อไม่ให้แผนที่โตเกินจำเป็น ลงมือจริงด้วย bird2 สามตัวใน network namespace, ตัดลิงก์แล้วดู route เปลี่ยนเองในหลักวินาที (TTL ใน ping เปลี่ยนจาก 63 เป็น 64 คือหลักฐานว่าเส้นทางสั้นลงจริง) พร้อมเขียน LSDB + Dijkstra ใน Go ที่ให้ตัวเลขตรงกับของจริงทีละตัว"
---

> 📅 เขียนเมื่อ: 1 ธันวาคม 2026 (เวลาไทย, UTC+7)
>
> **เครื่องที่รันบทนี้:** Raspberry Pi 5, Debian GNU/Linux 13 (trixie), kernel `6.18.60+rpt-rpi-2712`, aarch64 · Go `1.24.4` · bird2 `2.17.6` · iproute2 `6.15.0` (บรรทัดเวอร์ชันด้านล่างดึงจาก `out/00_env.txt` ในรอบรันเดียวกัน)
>
> ตัวเลขที่**วัดได้**ในบทมาจากไฟล์ใน `out/` ที่สร้างด้วย `bash run_all.sh` ทั้งหมด — แล็บทั้งห้องสร้างใหม่ได้ด้วย `lab.sh` (network namespace + bird2) และถูกรื้อทิ้งเมื่อจบสคริปต์
>
> 🛡️ **ขอบเขตของเดโม:** router ทั้งสามตัวในบทนี้เป็น network namespace บนเครื่องเราเอง (`ep18-r1`, `ep18-r2`, `ep18-r3`) ที่ต่อกันด้วย veth — ไม่มี traffic ออกนอกเครื่อง ไม่มีการสแกนหรือดัก packet ของใคร · การรัน bird2 เป็น root อยู่ใน namespace เหล่านั้น ไม่ได้แตะ routing table ของเครื่องจริง · `ip link set ... down` ที่เราสั่งในบทนี้ทำกับ veth ในแล็บของเราเท่านั้น

```text
kernel: 6.18.60+rpt-rpi-2712
arch: aarch64
os: Debian GNU/Linux 13 (trixie)
go_version: go1.24.4
system_go: go1.24.4
bird_version: 2.17.6
iproute2: 6.15.0
sysctl_ip_forward_default: 1
gofmt_unformatted_files: 0
go_vet: ok
go_test: ok
build_warnings: 0
```

---

## 0. ตั๋วที่ไม่มีคำว่า OSPF เขียนอยู่เลย

*ตั๋ว (ticket) = ใบแจ้งปัญหาที่คนเปิดเข้ามา*

ตั๋วจากทีม support: "เมื่อคืนช่วงสองทุ่มครึ่ง ผู้ใช้ชั้นสามเข้าเว็บในดาต้าเซ็นเตอร์อีกที่ไม่ได้ประมาณครึ่งชั่วโมง พอสามทุ่มสิบห้านาทีก็หายเอง — ทีม network บอกว่า 'สวิตช์ตัวหนึ่งมีปัญหา' แต่ไม่มีใครอธิบายได้ว่าทำไมมันหายเอง"

ตั๋วนี้มีคำตอบง่าย ๆ ที่ไม่เกี่ยวกับสวิตช์เลย: **พอลิงก์เส้นหนึ่งล่ม router ที่เหลือยังมีลิงก์อีกเส้นที่ใช้ได้ — แต่มันไม่รู้ว่าควรใช้** เพราะในตารางของมันมีแค่เส้นทางที่คนพิมพ์ใส่ไว้ตอนติดตั้ง ซึ่งชี้ไปทางเส้นที่ล่ม ตอนที่ลิงก์กลับมา มันจึง "หายเอง" ทั้งที่ไม่มีใครแก้อะไร

ใน [ตอนที่ 17](/blog/post.html?slug=2026-11-27-network-17-routing-basics-icmp) เราสร้างสถานการณ์นี้ด้วยมือ: ใส่ static route หนึ่งบรรทัด แล้วเห็นว่า route นั้นไม่รู้ตัวเลยตอนปลายทางไปไม่ถึง — kernel รับ route ที่ชี้ไป next hop ที่ไม่มีอยู่จริงได้ด้วยซ้ำ — static route คือ **ความตั้งใจของคน ณ เวลาหนึ่ง** ไม่ใช่คำอธิบายของ network ที่เปลี่ยนไปทุกวินาที

คำถามของบทนี้จึงตรง ๆ ว่า: **ถ้าไม่ให้คนพิมพ์ มันจะรู้ได้ยังไง**

![link-state กับ distance-vector: อีกฝั่งเดาจากคำบอกเล่า อีกฝั่งถือแผนที่ทั้งใบแล้วคำนวณเอง](/assets/diagrams/net18-01-linkstate-vs-dv.svg)

---

## 1. routing protocol คือสัญญาที่ router ใช้คุยกัน

คำว่า **routing protocol** (โปรโตคอลหาเส้นทาง) ไม่ใช่โปรโตคอลที่ขนข้อมูล — มันคือภาษาที่ router ใช้บอกกันว่า "ฉันเห็นอะไร" แล้วแต่ละตัวเอาข้อมูลนั้นไปสร้างตารางของตัวเอง

มีสองชั้นที่คนมักพูดปนกัน:

- **IGP (Interior Gateway Protocol)** — ใช้ **ภายใน** องค์กรหรือ network ที่มีเจ้าของเดียว เป้าหมายคือหาเส้นทางที่ดีที่สุดระหว่าง subnet ต่าง ๆ ในบ้านของตัวเอง ตัวอย่าง: OSPF, IS-IS, EIGRP, RIP[^1]
- **EGP (Exterior Gateway Protocol)** — ใช้ **ระหว่าง** องค์กร ที่แต่ละฝ่ายไม่ไว้ใจกันและมีนโยบายของตัวเอง สมัยนี้เหลือตัวเดียวที่ใช้จริงคือ BGP ซึ่งเป็นเรื่องของตอนหน้า

OSPF (Open Shortest Path First — หาเส้นทางที่สั้นที่สุดก่อน) เป็น IGP ตัวหนึ่ง และเป็นตัวที่เราจะใช้ทั้งบทนี้ — มันเปิด (open) ตามชื่อ คือมี RFC กลางให้ทุกเจ้าทำตามได้ ไม่ผูกกับยี่ห้อใดยี่ห้อหนึ่ง

ก่อนอ่านตาราง มีคำที่ต้องนิยามก่อน เพราะมันโผล่ทุกบรรทัดข้างล่างนี้:

- **converge** = ช่วงที่ทุก router ตกลง topology ใหม่จนตารางนิ่ง — ระหว่างนั้นบางตัวอาจยังใช้เส้นทางเก่า
- **distance-vector** = แต่ละตัวรู้แค่ตัวเลขที่เพื่อนบ้านบอก
- **link-state** = ทุกตัวถือแผนที่ทั้งใบ
- **SPF** (shortest path first = การรัน Dijkstra บน LSDB)
- **cost** = ราคาของลิงก์ที่ OSPF บวกรวม (สูตรเต็ม §2.2)

| ประเด็น | static route (ตอน 17) | distance-vector (RIP) | link-state (OSPF) |
|---|---|---|---|
| ใครตัดสินเส้นทาง | คน | router แต่ละตัว จากคำบอกเล่าของเพื่อนบ้าน | router แต่ละตัว จากแผนที่ที่ทุกคนมีเหมือนกัน |
| ต้อง config ตอน topology เปลี่ยน | ทุกครั้งที่เปลี่ยน | ไม่ต้อง แต่ converge ช้า | ไม่ต้อง และ converge เร็ว |
| รู้ topology แค่ไหน | เฉพาะเส้นที่คนพิมพ์ | รู้แค่ "เพื่อนบอกว่านู่นไกล X" | รู้ว่าใครต่อกับใคร cost เท่าไร |
| จุดอ่อนหลัก | ลิงก์ล่มแล้วไม่รู้ตัว | นับ hop ไม่มีที่สิ้นสุด (count-to-infinity) | กิน CPU/หน่วยความจำตอน flood (ส่ง LSA ต่อให้ทุก router ในโดเมน) และ SPF |

ตารางนี้คือแผนที่ของทั้งบท: เราจะไล่จากคอลัมน์ขวาสุดว่ามันทำงานยังไงจริง ๆ — และก่อนไปต่อ คุ้นเคยกับคำว่า prefix/subnet จาก [ตอนที่ 9](/blog/post.html?slug=2026-11-19-network-09-ip-address-cidr) กับ [ตอนที่ 10](/blog/post.html?slug=2026-11-20-network-10-subnetting-hands-on) ไว้แล้วก็ช่วยได้เยอะ เพราะ cost ในบทนี้คิด "ต่อ prefix" ไม่ใช่ "ต่อ router"

---

## 2. link-state: ทุก router ถือแผนที่ทั้งใบ

ความต่างข้อเดียวที่อธิบายทุกอย่างที่เหลือ: ใน OSPF **ทุก router มีแผนที่ของ network ทั้ง area เดียวกัน** — ไม่ใช่ตารางเส้นทางเดียวกัน แต่เป็น **แผนที่** เดียวกัน (ใครต่อกับใคร สายเท่าไร) แล้วแต่ละตัวเอาแผนที่นั้นมาคำนวณเส้นทางของตัวเองจากมุมของตัวเอง

RFC 2328 (RFC = เอกสารมาตรฐานอินเทอร์เน็ต) เป็นเอกสารฐานของ OSPF เวอร์ชัน 2 (เขียนปี 1998 และยังเป็นมาตรฐาน STD 54) พูดประโยคนี้ไว้ในบทคัดย่อ:

> "Each OSPF router maintains an identical database describing the Autonomous System's topology. From this database, a routing table is calculated by constructing a shortest-path tree."

แปลตรงตัว: *"router OSPF แต่ละตัวถือฐานข้อมูลที่เหมือนกันซึ่งอธิบาย topology ของ Autonomous System จากฐานข้อมูลนั้น ตารางเส้นทางถูกคำนวณโดยการสร้าง shortest-path tree"* — สองประโยคนี้คือ OSPF ทั้งหมด ที่เหลือเป็นรายละเอียดของคำว่า "เหมือนกัน" (ทำยังไงให้เหมือน) และ "คำนวณ" (ด้วยอัลกอริทึมอะไร)

### 2.1 ฐานข้อมูลนั้นชื่อ LSDB และมันประกอบจาก LSA

**LSDB (link-state database)** คือแผนที่ และมันไม่ได้ถูกส่งมาทั้งก้อนในครั้งเดียว — มันประกอบขึ้นจากชิ้นเล็ก ๆ ที่แต่ละ router ประกาศเอง เรียกว่า **LSA (link-state advertisement)** แต่ละตัว[^2]

**LSA** คือ "ประกาศสถานะของลิงก์" — ประโยคที่ router หนึ่งพูดเกี่ยวกับตัวเอง เช่น "ฉันคือ R1 ฉันมี interface l12 ต่อกับเพื่อนบ้านชื่อ R2 cost 10 และมี l13 ต่อกับ R3 cost 100" ไม่มีใครประกาศแทนคนอื่น ทุกคนประกาศของตัวเอง แล้วทุกคนเก็บสำเนาของทุกคน

ชนิดที่ต้องรู้ (นิยามของ type 1–5 อยู่ RFC 2328 §A.4.2–§A.4.5; รูปแบบ header กลางอยู่ §A.4.1):

**designated router (DR)** = router ที่ถูกเลือกเป็นตัวแทนประกาศแทนทุกคนบน broadcast network (เช่น Ethernet) · **ABR** = router ชายแดนระหว่าง area · **ASBR** = router ที่มีทางออกไปนอก OSPF

| Type | ชื่อ | ประกาศโดย | บอกอะไร |
|---|---|---|---|
| 1 | router-LSA | router ทุกตัว | interface ของตัวเอง + เพื่อนบ้าน + cost |
| 2 | network-LSA | designated router บน broadcast network | ใครอยู่บนสายเดียวกัน (แทนการประกาศ N x N) |
| 3 | summary-LSA (network) | ABR | "network ช่วงนี้ อยู่ area ผม ราคาเท่านี้" |
| 4 | summary-LSA (ASBR) | ABR | ทางไปยัง router ที่ต่อออกนอก OSPF |
| 5 | AS-external-LSA | ASBR | เส้นทางที่มาจากภายนอก OSPF เช่น redistributed (เส้นทางที่ดึงมาจาก static/BGP) |

ในแล็บของเราเป็นลิงก์ point-to-point ทั้งหมด จึงมีแค่ type 1 — และนั่นทำให้เห็นกลไกได้ชัดที่สุด

### 2.2 ลงมือ: router สามตัวที่คุย OSPF กันจริง

ผังในบทนี้เป็นสามเหลี่ยมเล็ก ๆ ที่มีทางถูกกับทางแพง:

```text
R1 --- 10.18.12.0/30 (10 Mbps, cost 10) --- R2
R2 --- 10.18.23.0/30 (10 Mbps, cost 10) --- R3
R1 --- 10.18.13.0/30 (1 Mbps, cost 100) --- R3
R3 --- dst0 10.18.30.1/24 (stub, cost 10)
```

`lab.sh` สร้างสาม namespace[^5] ต่อกันด้วย veth สามเส้น แล้วสตาร์ท bird2 (implementation OSPF แบบ open source ที่มีใน Debian) หนึ่งตัวในแต่ละ namespace — ไม่ต้องติดตั้ง hardware อะไรเลย:

```bash
sudo apt-get install -y bird2     # ครั้งเดียว
sudo bash lab.sh up               # สร้าง ns + สตาร์ท bird ทั้งสามตัว
```

config ของ R1 ที่ `lab.sh` สร้างให้ (นี่คือไฟล์จริงที่รันในรอบนี้ ไม่ใช่ตัวอย่างในหนังสือ):

```text
router id 10.18.0.1;
protocol device {}
protocol kernel { ipv4 { import all; export all; }; }
protocol direct { ipv4 { import all; }; }
protocol ospf v2 {
  ipv4 { import all; export none; };
  area 0.0.0.0 {
    interface "l12" { cost 10; hello 1; dead 3; };
    interface "l13" { cost 100; hello 1; dead 3; };
  };
}
```

อ่านสามบรรทัดสำคัญ:

- `protocol kernel { ... export all }` — bird ไม่ได้เขียนตารางลง kernel เองโดยอัตโนมัติ ต้องมี protocol นี้เป็นสะพาน (ถ้าลืม จะเห็น route ใน `birdc` แต่ `ping` ยังบอก `Network is unreachable` — เจอมาแล้วตอนทำแล็บนี้)
- `protocol direct { ipv4 { import all; } }` — ให้ bird รู้ว่ามี subnet ไหนต่อตรงกับ interface ไหน (แต่มันไม่ export เข้า OSPF: `export none` เพราะเราต้องการให้ network ถูกประกาศเป็น stub link (stub = network ปลายทางที่ไม่มี router อื่นต่อท้าย) ใน router-LSA ไม่ใช่ external)
- `interface "l12" { cost 10; hello 1; dead 3; }` — cost ที่เราตั้งเอง และ timer ที่ย่อลงเพื่อให้แล็บจบเร็ว (RFC 2328 กำหนดให้ dead interval เป็นพหุคูณของ hello — ตัวอย่างที่ใช้กันบ่อยคือ 4 เท่า: hello 10 วินาที → dead 40 วินาที)

ส่วน cost 10 กับ 100 ไม่ได้มาจากการเดา — มันมาจากสูตรที่ router ใช้กันจริง: **cost = reference bandwidth ÷ bandwidth ของ interface** โดย reference ที่ผู้ผลิตส่วนใหญ่ใช้เป็นค่าเริ่มต้นคือ 100 Mbps (RFC ไม่ได้กำหนดสูตรนี้ไว้ เป็นข้อตกลงของอุตสาหกรรม)[^6] ลิงก์ 10 Mbps จึง cost 10 และลิงก์ 1 Mbps จึง cost 100

ตารางที่ดึงจาก `ip addr` กับ `birdc show ospf interface` ของทั้งสามตัว:

```text
router  dev   address          cost
r1      l12   10.18.12.1/30      10
r1      l13   10.18.13.1/30     100
r2      l12   10.18.12.2/30      10
r2      l23   10.18.23.1/30      10
r3      l13   10.18.13.2/30     100
r3      l23   10.18.23.2/30      10
r3      dst0  10.18.30.1/24      10
```

(`dst0` เป็น dummy interface (interface ปลอมที่ไม่มีสายจริง) บน R3 ที่ประกาศเป็น stub — มันคือ "network ปลายทาง" ที่เราใช้ทดสอบว่ามีคนไปถึงไหม)

### 2.3 แผนที่เดียวกันจริงหรือเปล่า

นี่คือคำถามที่ต้องตอบด้วยหลักฐาน ไม่ใช่ด้วยคำอธิบาย — เราให้แต่ละตัวพิมพ์ LSDB ของตัวเองออกมา (ตัดคอลัมน์ Age/Sequence/Checksum ที่เปลี่ยนตลอดเวลาออก เพื่อให้เทียบกันได้ตรง ๆ):

```text
--- r1: birdc show ospf lsadb (ตัดคอลัมน์ Age/Sequence/Checksum ออก)
Type   LS ID           Router
0001   10.18.0.1       10.18.0.1
0001   10.18.0.2       10.18.0.2
0001   10.18.0.3       10.18.0.3
--- r2: birdc show ospf lsadb (ตัดคอลัมน์ Age/Sequence/Checksum ออก)
Type   LS ID           Router
0001   10.18.0.1       10.18.0.1
0001   10.18.0.2       10.18.0.2
0001   10.18.0.3       10.18.0.3
--- r3: birdc show ospf lsadb (ตัดคอลัมน์ Age/Sequence/Checksum ออก)
Type   LS ID           Router
0001   10.18.0.1       10.18.0.1
0001   10.18.0.2       10.18.0.2
0001   10.18.0.3       10.18.0.3
```

สาม router สามตาราง — และ**เนื้อในเหมือนกันทุกบรรทัด** สคริปต์ `run_all.sh` จึงเทียบด้วย `diff` แล้วเขียนผลลง `out/40_derived.txt` เป็น `lsdb_identical=1` ถ้าวันไหนไม่เหมือน มันจะหยุดทั้งรอบ

ลองคิดแบบ distance-vector ดูว่าจะต่างกันแค่ไหน: R1 จะรู้แค่ "ไป 10.18.30.0/24 ต้องผ่าน R2" โดยไม่รู้เลยว่า R2 ไปต่อทางไหน และไม่รู้ว่ามีอีกทางผ่าน R3 ที่อาจจะดีกว่าหรือแย่กว่า — RIP ไม่มีแผนที่ให้ดู มีแต่ตัวเลขที่เพื่อนบ้านบอก และถ้าเพื่อนบ้านเข้าใจผิด มันก็เชื่อ

---

## 3. Dijkstra: จากแผนที่เป็นตารางเส้นทาง

พอมอง LSDB เป็น **graph** (จุด = router, เส้น = link ที่มี cost) คำถาม "เส้นทางที่ดีที่สุดคืออะไร" กลายเป็นปัญหาคลาสสิก: shortest path บน graph ที่มีน้ำหนักทุกเส้นเป็นจำนวนบวก

อัลกอริทึมของ Dijkstra แก้ปัญหานี้ด้วยความคิดง่าย ๆ สองข้อ:

1. ถ้ารู้เส้นทางที่ถูกที่สุดไปยังจุดหนึ่งแล้ว การไปต่อจากจุดนั้นคือการบวก cost ของ link ถัดไป — ไม่มีทางลัดที่ซ่อนอยู่
2. เพราะ cost ไม่มีค่าลบ **จุดที่ cost ต่ำสุดในกลุ่มที่ยังไม่ปิด คือจุดที่ปิดได้เลย** ไม่ต้องรออะไรอีก

ทั้งหมดที่เหลือคือการทำสองข้อนี้ซ้ำจนครบทุกจุด และใช้ **priority queue** (คิวที่หยิบตัวเล็กสุดก่อน) ให้เร็วพอ[^3]

### 3.1 cost ของ interface ก่อน

```go
func ifCost(mbps int) (int, error) {
	if mbps <= 0 {
		return 0, fmt.Errorf("bandwidth ต้องมากกว่า 0 (ได้ %d)", mbps)
	}
	c := refMbps / mbps
	if c < 1 {
		c = 1 // 1 Gbps ขึ้นไป: OSPF ไม่มี cost 0
	}
	return c, nil
}
```

บรรทัด `if c < 1 { c = 1 }` ไม่ใช่การกันพลาดเล่น ๆ: RFC 2328 §C.3 เขียนไว้ว่า "The interface output cost must always be greater than 0." — ลิงก์ 10 Gbps ที่ reference 100 Mbps จะได้ cost 0 ตามสูตรดิบ ซึ่งทำให้เส้นทาง "ฟรี" และ Dijkstra ก็ยังทำงานได้แต่ผลลัพธ์จะไร้ความหมาย (ทุกเส้นทางราคาเท่ากัน) implementation จริงจึงปัดขึ้นเป็น 1 เสมอ

### 3.2 SPF: Dijkstra บน LSDB

ก่อนอ่านโค้ด มีสามอย่างใน snippet นี้ที่ Go ไม่ได้ให้ฟรี: `queue` คือ type ของเราเองที่ implement `heap.Interface` ครบ 5 เมธอด (`Len`/`Less`/`Swap`/`Push`/`Pop`) — Go ไม่มี priority queue ใน stdlib จึงต้องประกอบเองจาก `container/heap` · `heap.Pop(pq).(item)` คือ type assertion แปลง `interface{}` ที่ `heap` คืนมากลับเป็น struct `item` · และ `refMbps` เป็น const ระดับ package = 100 (ค่าอ้างอิงของสูตร cost ข้างบน)

```go
func dijkstra(adj map[string][]Edge, src string) dist {
	d := dist{cost: map[string]int{src: 0}, edge: map[string]Edge{}}
	seen := map[string]bool{}
	pq := &queue{{node: src, cost: 0}}

	for pq.Len() > 0 {
		cur := heap.Pop(pq).(item)
		if seen[cur.node] {
			continue
		}
		seen[cur.node] = true

		for _, e := range adj[cur.node] {
			next := cur.cost + e.Cost
			old, ok := d.cost[e.To]
			if ok && next >= old {
				continue
			}
			d.cost[e.To] = next
			if cur.node == src {
				d.edge[e.To] = e // ก้าวแรก: เก็บ next hop ของ link นี้
			} else {
				d.edge[e.To] = d.edge[cur.node]
			}
			heap.Push(pq, item{node: e.To, cost: next})
		}
	}
	return d
}
```

หกจุดที่ควรอ่านให้ช้า:

- `d := dist{cost: map[string]int{src: 0}}` — ระยะทางถึงตัวเองเป็น 0 และที่เหลือยังไม่รู้ (`ok == false`)
- priority queue เก็บ `(node, cost)` ไม่ได้เก็บทั้ง path — เพราะเราไม่ต้องการ path เราต้องการแค่ **ก้าวถัดไป**
- `if seen[cur.node] { continue }` — จุดที่ปิดแล้วไม่ต้องกลับมาแก้ (เพราะ cost ไม่มีค่าลบ) นี่คือหัวใจที่ทำให้มันเร็วกว่า Bellman-Ford (อัลกอริทึมอีกตัวที่ต้องไล่ซ้ำหลายรอบจนนิ่ง — ช้ากว่าเพราะคำนวณซ้ำ)
- `if ok && next >= old { continue }` — เจอทางที่ไม่ดีกว่าเดิมก็ข้าม (ไม่มีทางที่ดีกว่าได้อีก)
- `if cur.node == src { d.edge[e.To] = e }` — เพื่อนบ้านชั้นแรกคือ **next hop** ที่จะลงในตาราง
- `else { d.edge[e.To] = d.edge[cur.node] }` — จุดที่อยู่ไกลออกไป ใช้ next hop เดียวกับจุดก่อนหน้าในต้นไม้ (เราส่งของต่อให้คนนั้น ไม่ได้ส่งตรงไปปลายทาง)

ข้อสุดท้ายคือสิ่งที่คนเขียน simulator พลาดบ่อยที่สุด: **next hop ต้องเป็นเพื่อนบ้านที่ต่อตรง** ไม่ใช่ router กลางทางที่อยู่บนเส้นทาง — ในเทสต์ของบทนี้มีข้อหนึ่งที่ตรวจเรื่องนี้ตรง ๆ (`TestNextHopIsDirectNeighbor`)

ส่วนที่เหลือคือการแปลงต้นไม้เป็นตาราง: เอา prefix ที่แต่ละ router ประกาศ (ในที่นี้คือ stub network) ไปต่อกับจุดของ router เจ้าของบนต้นไม้ แล้วบวก cost ของ link สุดท้าย:

```go
func routes(t Topo, src string, down map[int]bool) []Route {
	d := dijkstra(adjacency(t, down), src)
	var out []Route
	for _, s := range t.Stubs {
		cost, ok := d.cost[s.Router]
		if !ok {
			continue
		}
		r := Route{Prefix: s.Prefix, Cost: cost + s.Cost, Via: "direct", Dev: s.Dev}
		if s.Router != src {
			e := d.edge[s.Router]
			r.Via, r.Dev = e.NextIP, e.Dev
		}
		out = append(out, r)
	}
	sort.Slice(out, func(i, j int) bool { return out[i].Prefix < out[j].Prefix })
	return out
}
```

สามบรรทัดที่ทำให้ตารางถูก: `cost + s.Cost` คือระยะทางถึง router เจ้าของ prefix **บวก** cost ของ link สุดท้ายที่ออกจาก router นั้น (ในแล็บนี้คือ 20 + 10 = 30 ที่ R1) · `Via = "direct"` ใช้เมื่อ prefix อยู่บนตัวเราเอง — ไม่มี next hop ให้ใส่ · และเมื่อเจ้าของ prefix คือตัวเราเอง `d.edge[src]` ไม่มีค่า (เราไม่เคย "ไปถึงตัวเอง" ผ่าน link ไหน) จึงต้องแยกกรณี ไม่ใช่ปล่อยให้ map ว่างกลายเป็น string ว่างเงียบ ๆ

### 3.3 ผลรัน: ตัวเลขที่ต้องตรงกับของจริง

รัน SPF จากทุก router ในแบบจำลอง แล้วพิมพ์ตารางที่แต่ละตัวจะติดตั้ง:

```text
จาก R1
  prefix            cost  via            dev
  10.18.30.0/24       30  10.18.12.2     l12
จาก R2
  prefix            cost  via            dev
  10.18.30.0/24       20  10.18.23.2     l23
จาก R3
  prefix            cost  via            dev
  10.18.30.0/24       10  direct         dst0
```

อ่านสามบรรทัด: R3 เห็น prefix ของตัวเองที่ cost 10 (ไม่ต้องผ่านใคร), R2 เห็น 20 (ผ่าน l23 หนึ่ง hop) และ R1 เห็น 30 (ผ่าน R2 สอง hop: 10 + 10 + 10)

ทีนี้เทียบกับของจริง — `bird` คำนวณเองจาก LSDB ที่มัน flood กันไปมา ไม่ได้อ่านค่าจากโค้ดเรา:

```text
bird_cost_before=30
bird_cost_after=110
go_cost_before=30
go_cost_after=110
cost_match=1
lsdb_identical=1
namespaces_left=0
go_lsdb_flat=24
go_lsdb_areas=10
go_reduction_pct=58
```

`cost_match=1` คือประโยคที่เราอยากได้จากทุก simulator: **โค้ดของเราเข้าใจกฎเดียวกับ implementation จริง** ทั้งก่อนและหลังลิงก์ล่ม ถ้ามันเป็น 0 สคริปต์จะไม่ยอมไปต่อ — เพราะนั่นแปลว่าเรากำลังสอนสิ่งที่ไม่มีใครทำแบบนั้น

---

## 4. areas: ทำไมต้องแบ่งแผนที่

ถ้า LSDB คือแผนที่ทั้ง network และทุก router ต้องถือสำเนาเต็ม ๆ ปัญหาก็ตรงไปตรงมา: **แผนที่ยิ่งใหญ่ ต้นทุนยิ่งสูง** และมันโตสองทางพร้อมกัน

- **หน่วยความจำ** — ทุก router เก็บ LSA ของทุกคนในโดเมน
- **การ flood** — topology เปลี่ยนหนึ่งจุด ต้องบอกทุกคนในโดเมน
- **การคำนวณ** — SPF ใหม่ทั้งกราฟ ทุกครั้งที่เปลี่ยน

network องค์กรขนาดกลางสองร้อย router ยังพอไหว แต่พอเป็น network ผู้ให้บริการหรือองค์กรใหญ่ที่ router แตะพัน เครื่องรุ่นเล็ก ๆ จะเริ่มมีปัญหาเรื่องหน่วยความจำและ CPU เวลามี link กระพริบพร้อมกันหลายจุด

ทางออกของ OSPF คือ **area** — แบ่ง network เป็นกลุ่มย่อย แต่ละ area มี LSDB ของตัวเอง และ **topology ภายใน area ไม่ถูกเปิดเผยออกนอก area**:

> "The topology of an area is hidden from the rest of the Autonomous System. This information hiding enables a significant reduction in routing traffic."

area ที่พิเศษคือ **area 0** (เขียนเต็มว่า `0.0.0.0`) ซึ่งเรียกว่า **backbone** — ทุก area ที่ไม่ใช่ backbone ต้องต่อกับ backbone และ traffic ข้าม area ต้องวิ่งผ่าน backbone (RFC 2328 §3.2 เปรียบเทียบรูปร่างนี้ว่าเป็นดาว โดยมี backbone เป็นดุมล้อ)

ตัวละครใหม่ที่โผล่มาเพราะ area คือ **ABR (area border router)**: router ที่มี interface อยู่ในหลาย area มันรันอัลกอริทึมแยก area ละชุด และทำหน้าที่ **สรุป** topology ของ area ตัวเองเป็น summary-LSA ส่งเข้า backbone เพื่อให้ area อื่นรู้แค่ "network ช่วงนี้อยู่ทางผม ราคาเท่านี้" — ไม่ต้องรู้ว่าใน area นั้นมี router กี่ตัว ต่อกันยังไง

![แบ่ง area แล้ว LSDB ต่อ router เล็กลง และขอบเขตการ flood แคบลง](/assets/diagrams/net18-03-areas.svg)

โมเดลนับจำนวนในโค้ดของบทนี้ (ไม่ใช่การวัด — เป็นการนับเชิงโครงสร้าง ว่าแต่ละ router ต้องถือ LSA กี่ตัว) เทียบ 24 router แบบ area เดียว กับ 3 area x 8 router โดยแต่ละ ABR ประกาศ summary หนึ่งตัวต่อ area ที่เหลือ:

```text
แบบ          LSDB/router SPF nodes  flood/change
area เดียว   24          24         24
3 area x 8   10          8          8
lsdb_entries flat=24 areas=10 reduction_pct=58
```

ตัวเลข `10` มาจาก 8 (router ใน area ตัวเอง) + 2 (summary จาก ABR ที่ประกาศ area อื่นให้) — นับเฉพาะ internal router; ABR ถือ LSDB ของทุก area ที่ตัวเองต่อ — และมันลด LSDB ต่อ router ลง 58% พร้อมกับลดขอบเขตการ flood จาก 24 เหลือ 8 ปลายทางต่อการเปลี่ยนแปลงหนึ่งครั้ง (SPF บนกราฟ 8 จุดก็ถูกกว่ากราฟ 24 จุด เพราะงานต่อรอบโตตามจำนวนจุดกับเส้นในกราฟ)

ข้อควรระวังที่ต้องพูดให้ชัด: **area ไม่ได้ทำให้ network เร็วขึ้น** มันแลก "ความละเอียดของแผนที่" กับ "ขนาดของงานที่ทุกคนต้องทำ" — และการแลกนี้มีราคาคือ เส้นทางที่ optimal ที่สุดของทั้ง network อาจถูกซ่อนอยู่หลัง ABR ที่เลือกทาง "ดีพอ" แทนที่จะดีที่สุด นี่คือเหตุผลที่การออกแบบ area (และตำแหน่งของ ABR) เป็นงานของคน ไม่ใช่งานของโปรโตคอล

---

## 5. วันที่ลิงก์ขาด: LSA ใหม่ → flood → SPF → route เปลี่ยน

ถึงจุดที่ทุกอย่างที่เรียนมาบรรจบกัน นี่คือลำดับเหตุการณ์ที่เกิดจริงในแล็บ เมื่อเราสั่ง `ip link set l12 down`:

![ตัดลิงก์เดียว: LSA ใหม่ถูก flood, SPF คำนวณใหม่, ตารางเปลี่ยนจาก l12 ไป l13](/assets/diagrams/net18-02-failover.svg)

**ขั้นที่ 1 — router รู้ว่าลิงก์ตาย** สองทางที่ต่างกันมาก: การ์ดที่ link down จะแจ้งเหตุการณ์ให้ kernel ทันที (กรณีของเรา) แต่ถ้าลิงก์ "เงียบ" โดยไม่แจ้ง (เช่นผ่านอุปกรณ์กลางที่ตาย) router จะรู้ก็ต่อเมื่อ **ไม่ได้รับ Hello ครบ dead interval** ซึ่ง RFC กำหนดให้เป็นพหุคูณของ hello (ตัวอย่าง 4 เท่า: hello 10 → dead 40 วินาที) — ความต่างนี้คือความต่างระหว่าง "รู้ในหลักวินาที" กับ "รู้ในหลักนาที" และเป็นเหตุผลที่คนตั้ง hello/dead ให้สั้นลงในงานที่ต้องการ converge เร็ว

**ขั้นที่ 2 — ออก LSA ใหม่** R1 สร้าง router-LSA ใหม่ที่ไม่มีการกล่าวถึง l12 แล้วเพิ่ม **sequence number** ขึ้น (LSA ทุกตัวมีหมายเลขลำดับของตัวเอง ใช้ตัดสินว่าสำเนาไหนใหม่กว่า) — ในแล็บนี้ sequence ของ R1 ขยับแบบนี้ (จำนวนครั้งที่ bump ขึ้นกับว่า bird ออก LSA ใหม่กี่หนระหว่างนั้น สคริปต์จึงตรวจด้วยตัวเลขว่า "ใหม่กว่าของเดิม"):

```text
--- r1: router-LSA ของ R1 (sequence ก่อน → หลังลิงก์ล่ม)
ก่อน  0x80000002
หลัง  0x80000003
bumped=1
```

`bumped=1` คือประตูของสคริปต์ — มันแปลง hex เป็นตัวเลขแล้วยืนยันว่า sequence ใหม่มากกว่าของเดิมจริง (ถ้าน้อยกว่า รอบนั้นหยุดทันที เพราะแปลว่าเรียงลำดับเหตุการณ์ผิด)

มีข้อจำกัดที่ RFC กำหนดไว้เพื่อกัน LSA ท่วม: LSA ตัวเดิมจะถูกออกใหม่ถี่กว่า **MinLSInterval = 5 วินาที** ไม่ได้ และฝั่งรับจะทิ้งสำเนาที่มาเร็วกว่า **MinLSArrival = 1 วินาที** ต่อตัว

**ขั้นที่ 3 — flood ไปทุกคน** LSA ใหม่ถูกส่งใน Link State Update ไปทุก adjacency (คู่ router ที่เป็นเพื่อนกันแล้ว — แลก LSDB กันได้) และทุกคนที่รับต้องตอบ acknowledgment (เป็น flooding ที่ **reliable** ไม่ใช่ best-effort) — ถ้า ack หาย มันจะส่งซ้ำจนได้ นี่คือกลไกที่ทำให้ทุกคนจบลงด้วย LSDB เดียวกัน

**ขั้นที่ 4 — ทุกคนคำนวณ SPF ใหม่** ไม่มีใคร "บอก" เส้นทางใหม่ให้ใคร ทุกตัวรัน Dijkstra ของตัวเองจาก LSDB ที่เพิ่งอัปเดต แล้วติดตั้งผลลงตาราง

มาดูหลักฐานจากเครื่องจริง — เอาเฉพาะสอง prefix ที่ R1 ไม่ได้ต่อตรง (คือของที่มันต้องเรียนจาก OSPF) ก่อนลิงก์ล่ม ตารางของ R1 คือ:

```text
--- r1: ip route show — เฉพาะ prefix ที่เรียนมาจาก OSPF (ก่อนลิงก์ l12 ล่ม)
10.18.23.0/30 via 10.18.12.2 dev l12 proto bird metric 32 
10.18.30.0/24 via 10.18.12.2 dev l12 proto bird metric 32 
```

อ่านบรรทัดนี้ให้ถูกชั้น: `proto bird metric 32` **ไม่ใช่ OSPF cost** — 32 คือ kernel metric ที่ bird ใส่ตอน export route ลง kernel และมันไม่ขยับเลยทั้งก่อนและหลังลิงก์ล่ม ทั้งที่ cost ของ OSPF เปลี่ยนจาก 30 เป็น 110 ส่วน OSPF cost ดูได้จาก `birdc show route` เป็นเลขหลังเครื่องหมาย `/` (เช่น `(150/30)`) หรือ field `OSPF.metric1` — สองตัวนี้อยู่คนละชั้น จึงไม่ควรเอามาเทียบกันตรง ๆ

และ ping ไปที่ network ปลายทางได้ `ttl=63`:

```text
--- r1: ping 10.18.30.1 (ก่อนลิงก์ล่ม)
64 bytes from 10.18.30.1: icmp_seq=1 ttl=63
64 bytes from 10.18.30.1: icmp_seq=2 ttl=63
2 packets transmitted, 2 received, 0% packet loss
```

`ttl=63` แปลว่า packet ถูก router ระหว่างทางลด TTL ไปหนึ่งครั้ง — คือผ่าน R2 หนึ่งตัว (ปลายทางเองไม่ลด TTL ของ packet ที่ถึงแล้ว) จำตัวเลขนี้ไว้

สั่งตัดลิงก์:

```text
--- r1: ip link set l12 down
--- r2: ip link set l12 down
```

หลังรอให้ converge ตารางของ R1 กลายเป็น:

```text
--- r1: ip route show — เฉพาะ prefix ที่เรียนมาจาก OSPF (หลังลิงก์ l12 ล่ม)
10.18.23.0/30 via 10.18.13.2 dev l13 proto bird metric 32 
10.18.30.0/24 via 10.18.13.2 dev l13 proto bird metric 32 
```

ตารางข้างบนกรองเฉพาะ prefix ที่ R1 เรียนมาจาก OSPF แต่ถ้าดู `ip route show` ทั้งตาราง จะเห็นว่ามีสองบรรทัดของ `10.18.12.0/30` ที่หายไปทั้งคู่: connected route ที่ kernel สร้างจาก l12 (พอ interface down ก็ถอดทิ้ง) และ direct route ที่ bird ติดตั้งให้ subnet เดียวกัน — และคราวนี้ทั้งคู่ **ไม่กลับมาเลย** เพราะ subnet ของลิงก์ p2p ไม่มีใครประกาศแทน: แต่ละฝั่งประกาศ subnet ของตัวเองเป็น stub link อยู่ใน router-LSA ของตัวเอง พอ l12 ดาวน์ทั้งสองข้าง ก็ไม่มี router-LSA ตัวไหนอ้างถึง `10.18.12.0/30` อีก มันจึงหายไปจาก LSDB ทั้งใบ — ไม่ใช่แค่หายจากตารางของ R1 — และ l13 ที่ยังอยู่ก็ประกาศแทนไม่ได้ เพราะ subnet นี้ไม่เคยอยู่บนลิงก์ของมัน · หลังดาวน์ตารางของ R1 ว่างไปราวสองวินาทีก่อน (connected กับ direct ของ l12 หายทันที) แล้วมีช่วงสั้น ๆ ราวหนึ่งถึงสองวินาทีที่ `10.18.12.0/30` โผล่กลับมาทาง l13 — นั่นคือสำเนา router-LSA เก่าของ R2 ที่ยังค้างอยู่ใน LSDB เพราะ R2 ออก LSA ใหม่ได้ไม่ถี่กว่า MinLSInterval พอสำเนาใหม่มาถึงก็หายไปถาวร: จังหวะนั้นหลอกตาได้ง่ายมาก ถ้าไปเก็บผลรันตอนนั้นจะเห็นเป็น prefix ที่กลับมาแล้ว ทั้งที่มันแค่ยังไม่ทันหาย

```text
--- r1: ip route show (ทั้งตาราง ก่อนลิงก์ l12 ล่ม)
10.18.12.0/30 dev l12 proto kernel scope link src 10.18.12.1 
10.18.12.0/30 dev l12 proto bird scope link metric 32 
10.18.13.0/30 dev l13 proto kernel scope link src 10.18.13.1 
10.18.13.0/30 dev l13 proto bird scope link metric 32 
10.18.23.0/30 via 10.18.12.2 dev l12 proto bird metric 32 
10.18.30.0/24 via 10.18.12.2 dev l12 proto bird metric 32 
--- r1: ip route show (ทั้งตาราง หลังลิงก์ l12 ล่ม)
10.18.13.0/30 dev l13 proto kernel scope link src 10.18.13.1 
10.18.13.0/30 dev l13 proto bird scope link metric 32 
10.18.23.0/30 via 10.18.13.2 dev l13 proto bird metric 32 
10.18.30.0/24 via 10.18.13.2 dev l13 proto bird metric 32 
```

และ neighbor ที่เหลือมีตัวเดียว:

```text
--- r1: birdc show ospf neighbors (หลังลิงก์ล่ม, ตัด DTime ที่นับถอยหลังออก)
Router ID   State     Interface  Router IP
10.18.0.3 Full/PtP l13 10.18.13.2
```

สองคอลัมน์ท้ายอ่านว่า: **Full** = เป็นเพื่อนกันครบแล้ว (แลก LSDB จบ) · **PtP** = ลิงก์ point-to-point (ไม่มี DR บนลิงก์นี้)

สิ่งที่เกิดขึ้นคือเส้นทางทั้งเส้นย้ายจาก `l12` ไป `l13` — และ ping ก็ยังผ่าน:

```text
--- r1: ping 10.18.30.1 (หลังลิงก์ล่ม — ทางใหม่ผ่าน l13)
64 bytes from 10.18.30.1: icmp_seq=1 ttl=64
64 bytes from 10.18.30.1: icmp_seq=2 ttl=64
2 packets transmitted, 2 received, 0% packet loss
```

อ่าน `ttl` ของสองผลรันเทียบกันให้ดี: **63 → 64** ไม่ใช่ตัวเลขที่บังเอิญ มันคือหลักฐานว่าเส้นทางใหม่ **สั้นลงหนึ่ง hop** เพราะ R3 เป็นเพื่อนบ้านที่ต่อตรงกับ R1 ผ่าน l13 แล้ว (ไม่ต้องผ่าน R2 อีก) ทั้งที่ cost ในตารางเพิ่มจาก 30 เป็น 110 — "สั้นลง" ในที่นี้หมายถึงจำนวน hop ไม่ใช่ cost เพราะ l13 เป็นลิงก์ 1 Mbps ที่แพงกว่า

ส่วน R2 ไม่เปลี่ยนอะไรเลย เพราะเส้นทางของมันไป R3 ไม่เคยผ่าน l12 — นี่คือจุดที่คนเข้าใจผิดบ่อย: **เวลาลิงก์ล่ม ไม่ใช่ทุกเครื่องต้องเปลี่ยน** เครื่องที่เส้นทางไม่ผ่านลิงก์นั้นจะไม่รู้สึกอะไรเลย

และถ้าให้แบบจำลองของเราเล่าเรื่องเดียวกัน:

```text
ก่อน: ลิงก์ l12 (R1-R2) ยังดี
  R1  10.18.30.0/24    cost 30   via 10.18.12.2  dev l12
  R2  10.18.30.0/24    cost 20   via 10.18.23.2  dev l23
  R3  10.18.30.0/24    cost 10   via direct      dev dst0

หลัง: ip link set l12 down ที่ R1 และ R2
  R1 ออก router-LSA ใหม่ seq +1 (ไม่มี l12) → flood ไป R2, R3
  R2 ออก router-LSA ใหม่ seq +1 (ไม่มี l12) → flood ไป R1, R3
  R1  10.18.30.0/24    cost 110  via 10.18.13.2  dev l13
  R2  10.18.30.0/24    cost 20   via 10.18.23.2  dev l23
  R3  10.18.30.0/24    cost 10   via direct      dev dst0
```

ตัวเลข 30 → 110 ตรงกับของจริง และ R2 ยังเป็น 20 ทั้งก่อนและหลัง — สอง implementation ที่เขียนจากคนละภาษา (Go กับ C ของ bird) เห็นตรงกัน เพราะทั้งคู่ทำตามกฎเดียวกันใน RFC

### 5.1 สิ่งที่ OSPF ให้เพิ่มมาโดยไม่ต้องขอ: ECMP

มีรายละเอียดเล็ก ๆ ที่โผล่มาเองในผลรัน: **ก่อนลิงก์ล่ม** R2 มีเส้นทางไป `10.18.13.0/30` สองเส้นที่ cost เท่ากันพอดี (ผ่าน l12 กับผ่าน l23) และ bird ติดตั้งทั้งคู่:

```text
--- r2: birdc show route 10.18.13.0/30 ก่อนลิงก์ล่ม (สองทาง cost เท่ากัน = ECMP)
10.18.13.0/30        unicast [ospf1] * I (150/110) [10.18.0.3]
	via 10.18.12.1 on l12 weight 1
	via 10.18.23.2 on l23 weight 1
```

อ่านบรรทัดนั้น: `(150/110)` = administrative distance / cost (administrative distance คือค่าน้ำหนักที่ใช้ตัดสินว่าเมื่อหลายโปรโตคอลบอกเส้นทางเดียวกัน เราจะเชื่อตัวไหน — bird เรียก 150 ว่า preference) · `*` = route ที่เลือก · `I` = เรียนจาก IGP

นี่คือ **ECMP (equal-cost multipath)**: เมื่อมีหลายเส้นทางราคาเท่ากัน OSPF ไม่เลือกอันเดียว — มันให้ตารางเก็บหลาย next hop แล้ว kernel กระจาย packet ไปตามนั้น (ปกติแบบ per-flow ด้วย hash ของ 5-tuple เพื่อไม่ให้ packet ใน connection เดียวสลับทางจนเรียงลำดับผิด)[^4] static route ทำแบบนี้ไม่ได้เลยถ้าไม่ใช้ multipath route ที่ต้อง config มือ — และมันเป็นสภาพชั่วคราว: พอ l12 ล่ม ทางผ่าน l12 หายจากตาราง เหลือทางเดียวผ่าน l23 (ECMP มีให้ใช้ก็ต่อเมื่อยังมีหลายทางที่ใช้ได้พร้อมกัน)

---

## 6. กับดักที่เจอในงานจริง

**6.1 hello/dead ไม่ตรงกัน = เป็นเพื่อนกันไม่ได้** ค่า HelloInterval กับ RouterDeadInterval ต้องเท่ากันทั้งสองฝั่ง ไม่งั้น Hello ถูกทิ้งเงียบ ๆ และ adjacency ไม่ขึ้น · อาการคือ "ping กันได้ แต่ OSPF ไม่เห็นกัน" ซึ่งหลอกคนได้เยอะ เพราะ ping พิสูจน์แค่ layer 3 ถึงกัน ไม่ได้พิสูจน์ว่าโปรโตคอลตกลงกันได้

**6.2 MTU ไม่ตรงกัน = ค้างที่ ExStart** ตอนแลก LSDB (Database Description) ทั้งสองฝั่งต้องตกลง MTU ถ้าไม่ตรง adjacency จะค้างที่สถานะ ExStart/Exchange ตลอดกาล · ในงานจริงอาการนี้มาในรูป "บางคู่เป็นเพื่อนกัน บางคู่ไม่เป็น" ทั้งที่ config เหมือนกัน — ต่างกันที่ MTU ของ interface

**6.3 area ไม่ตรงกัน = ไม่เป็นเพื่อนกัน** router ที่ประกาศ area ต่างกันจะไม่สร้าง adjacency แม้จะต่อสายเดียวกัน — เพราะ LSDB ของคนละ area เป็นคนละแผนที่ · นี่คือกับดักตอนต่อ router ใหม่เข้าห้อง MDF ที่มี area หลายตัว

**6.4 cost ไม่สมมาตร = ไปทางหนึ่ง กลับอีกทาง** cost เป็นค่าราย interface ไม่ใช่ราย link ถ้าตั้งไม่เท่ากันสองฝั่ง เส้นทางขาไปกับขากลับจะคนละทาง และ firewall ที่จำ state จะเห็น packet ขากลับเป็นของแปลกปลอม (บทเรียนเดียวกับตอนที่ 17 ข้อ 9.6)

**6.5 ลืม `protocol kernel` ใน bird** เจอเองในรอบแรกของการทำแล็บ: `birdc show route` มี route ครบ แต่ `ping` ยัง `Network is unreachable` เพราะ bird ไม่ได้เขียนลง kernel — ตรวจให้เห็นทั้งสองชั้นเสมอ (`birdc show route` = มุมของโปรโตคอล, `ip route` = มุมของ kernel)

**6.6 เปิด OSPF กว้างเกินไป** OSPF ไม่มีการพิสูจน์ตัวตนโดยค่าเริ่มต้น (OSPFv2 ใช้ simple password/MD5 ได้ แต่ไม่ใช่ default — OSPFv3 ถึงกับย้ายเรื่องนี้ไปให้ IPsec แทน[^7]) ใครต่อเข้า network และพูด OSPF ได้ ก็สามารถประกาศเส้นทางปลอมได้ · ทางปฏิบัติคือเปิด OSPF เฉพาะ interface ที่ควร และใช้ authentication — คิดเหมือนตอนเปิด service ใด ๆ ที่รับ input จากภายนอก

**6.7 stub area กับ default route** area ที่ประกาศเป็น stub (stub area = area ที่ไม่รับ LSA จากภายนอก — คนละเรื่องกับ stub link) จะไม่รับ AS-external-LSA แต่ใช้ default route แทน — ถ้าลืมว่า area ไหนเป็น stub จะงงว่าทำไม route ภายนอกหายไปทั้งที่ router ปลายทางมี

**6.8 คิดว่า SPF ทำงานทุกครั้งที่ packet ผ่าน** ไม่ใช่ — SPF คือการคำนวณตอน topology เปลี่ยน ส่วนการ forward ทุก packet ใช้ตารางที่คำนวณไว้แล้ว (เหมือน longest prefix match ในตอนที่ 17) นี่คือเหตุผลที่ network ที่ topology นิ่งสนิทกิน CPU น้อยมาก แม้ traffic จะสูง

---

## 7. โจทย์

### 7.1 Drill — แปดข้อที่ตอบได้จากผลรันในบทนี้

1. `out/01_topology.txt` แสดง l13 (1 Mbps) cost 100 และ l12 (10 Mbps) cost 10 — สองตัวเลขนี้มาจากสูตรอะไร และถ้าเปลี่ยน reference bandwidth เป็น 1 Gbps ตัวเลขของทั้งสองเส้นจะกลายเป็นเท่าไร
2. `out/14_lsdb_all.txt` ทั้งสาม router มี LSDB เหมือนกันเป๊ะ — ถ้าเป็น RIP ตารางของสามตัวนี้จะเหมือนกันไหม เพราะอะไรจึงต่าง
3. `out/32_go_spf.txt` R2 เห็น prefix ที่ cost 20 แต่ R1 เห็น 30 — ส่วนต่าง 10 มาจากไหน (ตอบด้วยการชี้ link ไม่ใช่การเดา)
4. `out/40_derived.txt` มีทั้ง `bird_cost_before` และ `go_cost_before` — ทำไมเราต้องเทียบสองตัวนี้ ไม่เชื่อตัวใดตัวหนึ่งไปเลย
5. `out/20_route_r1_before.txt` กับ `out/23_route_r1_after.txt` — ทั้งสองบรรทัดเปลี่ยน `dev` จาก `l12` เป็น `l13` พร้อมกันเพราะอะไร และดู `out/29_route_r1_full.txt` (ตารางดิบทั้งตาราง ก่อน/หลัง) — ทำไม `10.18.12.0/30` หายไปทั้งสองบรรทัดและไม่โผล่กลับมาเลย ทั้งที่ R1 ยังมี l13 ไป R3 — มันหายจาก LSDB หรือแค่ไม่มีใครประกาศ
6. `out/25_ping_after.txt` ได้ `ttl=64` ในขณะที่ก่อนล่มได้ `ttl=63` — อธิบายความต่างนี้โดยไม่ใช้คำว่า "บังเอิญ"
7. `out/24_neighbors_after.txt` เหลือ neighbor เดียว — ถ้าเราไม่ได้ตัดลิงก์ด้วย `ip link set down` แต่ปล่อยให้สายขาดจริงโดยที่การ์ดไม่รู้ตัว R1 จะใช้เวลานานแค่ไหนจึงจะรู้ (อ้างค่าจาก RFC ไม่ใช่จากความรู้สึก)
8. `out/28_ecmp_r2.txt` แสดงสอง next hop ที่ cost เท่ากัน — ถ้าเราเปลี่ยน cost ของ l23 จาก 10 เป็น 20 ผลจะเหลือกี่ next hop และเพราะอะไร

### 7.2 Mini-project — `spfmini`: simulator ที่เถียงกับของจริงได้

เป้าหมาย: เครื่องมือที่รับ topology จากไฟล์ แล้วตอบคำถามเดียวกับที่ bird ตอบ — และพิสูจน์ว่าตัวเลขตรงกัน

ข้อกำหนดขั้นต่ำ:

1. อ่าน topology จากไฟล์ CSV (`link,a_dev,a_ip,b_dev,b_ip,mbps`) — ห้าม hardcode ผังในโค้ด · ตรวจ input ทุกบรรทัดและบอกเลขบรรทัดที่ผิด ไม่ใช่ panic
2. คำนวณ cost จาก bandwidth ด้วย reference ที่ตั้งได้ (`-ref 100`) และปฏิเสธ bandwidth 0
3. รัน SPF จากทุก router แล้วพิมพ์ตาราง (prefix, cost, next hop, interface) — เรียงให้คงที่ (deterministic) ทุกครั้ง
4. มีโหมด `-flap <link>` ที่ตัดลิงก์หนึ่งเส้นแล้วพิมพ์ตารางก่อน/หลัง พร้อมรายงานว่า router ตัวไหนเปลี่ยน และตัวไหนไม่เปลี่ยน
5. รองรับ ECMP: เมื่อมีหลาย next hop ที่ cost เท่ากัน ให้พิมพ์ทุกตัว (ไม่ใช่เลือกตัวแรก) และเพิ่ม `-json` สำหรับเอาไปเทียบกับ `birdc show route` ในสคริปต์
6. เขียนเทสต์อย่างน้อยสี่ตัว: cost formula, next hop ต้องเป็นเพื่อนบ้านที่ต่อตรง, ไม่มีเส้นทางต้องได้ตารางว่าง (ไม่ใช่ cost 0), และ failover ต้องได้ cost ใหม่ที่ตรงกับที่คำนวณมือ

เกณฑ์ผ่าน: รันกับ topology ของบทนี้แล้วได้ `cost_before=30` และ `cost_after=110` ตรงกับ `out/40_derived.txt` — และถ้าเปลี่ยน cost ของ l13 จาก 100 เป็น 15 คำตอบของ drill ข้อ 1 ต้องเปลี่ยนตามอย่างที่คำนวณได้ด้วยมือ (ถ้าไม่ตรง แปลว่าโค้ดอ่าน topology ผิด ไม่ใช่ผลรันผิด)

---

## สรุป

- **static route คือความตั้งใจของคน, routing protocol คือคำอธิบายของ network** — OSPF แก้ปัญหาที่ static route แก้ไม่ได้: รู้ตัวเมื่อ topology เปลี่ยน และหาเส้นทางใหม่เองโดยไม่มีคนสั่ง
- **link-state = ทุก router ถือแผนที่เดียวกัน (LSDB) แล้วคำนวณเอง** — แผนที่ประกอบจาก LSA ที่แต่ละตัวประกาศเรื่องของตัวเอง ไม่มีใครประกาศแทนใคร
- **Dijkstra ทำงานบนแผนที่นั้น** และสิ่งที่ลงในตารางไม่ใช่ path ทั้งเส้น แต่เป็น **next hop** ตัวแรก — จุดที่โค้ด simulator พลาดบ่อยที่สุด
- **cost = reference bandwidth ÷ bandwidth** (reference 100 Mbps เป็นค่าเริ่มต้นของอุตสาหกรรม ไม่ใช่ของ RFC) และ cost ต้องมากกว่า 0 เสมอ
- **areas มีไว้ลดขนาดงาน**: LSDB ต่อ router เล็กลง, ขอบเขตการ flood แคบลง, SPF ถูกลงเพราะกราฟเล็กลง — แลกกับความละเอียดของเส้นทางที่หายไปหลัง ABR และกฎที่ว่า ทุก area ต้องต่อกับ backbone (area 0)
- **เวลาลิงก์ล่ม ลำดับคือ: รู้ตัว → LSA ใหม่ (sequence มากกว่าเดิม) → flood พร้อม ack → ทุกคนรัน SPF → ตารางเปลี่ยน** ไม่มีใครสั่งใคร ทุกคนคำนวณจากข้อเท็จจริงชุดเดียวกัน
- **หลักฐานว่าเส้นทางเปลี่ยนจริงอยู่ใน `ttl`** — 63 → 64 เพราะ path สั้นลงหนึ่ง hop แม้ cost จะเพิ่มขึ้นมาก็ตาม
- **ตัวเลขของ simulator ต้องเท่ากับตัวเลขของ implementation จริง** (`cost_match=1`) ไม่งั้นสิ่งที่เราสอนคือความเข้าใจผิดที่ดูดี

จากตรงนี้ คำถามถัดไปจะเปลี่ยนอีกชั้น: OSPF ทำให้ router **ในบ้านหลังเดียวกัน** เห็นตรงกันได้ แล้ว router ขององค์กรอื่นที่เราไม่รู้จักและไม่ไว้ใจล่ะ — internet ทั้งโลกไม่ได้มี RFC เดียวที่ทุกคนทำตามแบบ OSPF และไม่มีใครอยากให้คนอื่นกำหนดเส้นทางของตัวเอง นั่นคือโลกของ BGP ในตอนหน้า

← ตอนก่อน: [Routing พื้นฐาน: routing table, default gateway และ ICMP ที่เล่าให้ฟังว่า packet ตายที่ไหน](/blog/post.html?slug=2026-11-27-network-17-routing-basics-icmp)

ตอนถัดไป → BGP: exterior routing, autonomous system และทำไม internet ถึง "เลือกทาง" แบบที่มันเลือก (ตอนที่ 19)

---

## เชิงอรรถ

[^1]: **IGP กับ EGP** — IGP ใช้ภายในโดเมนที่บริหารโดยองค์กรเดียว (OSPF, IS-IS, RIP, EIGRP) ส่วน EGP ใช้เชื่อมระหว่างโดเมนที่บริหารแยกกัน ซึ่งปัจจุบันเหลือ BGP เป็นหลัก คำว่า "autonomous system" (AS) ในที่นี้หมายถึงกลุ่ม network ที่อยู่ภายใต้การบริหารเดียวและมีเลข AS ของตัวเอง — ตัวเลขนี้จะกลับมาเต็ม ๆ ในตอนที่ 19

[^2]: **LSA (link-state advertisement)** — ชิ้นข้อมูลที่ router ประกาศเกี่ยวกับตัวเอง แต่ละ LSA มี header ที่ประกอบด้วย LS type, Link State ID, Advertising Router, **LS sequence number** (ใช้ตัดสินว่าสำเนาไหนใหม่กว่า), LS age (อายุเป็นวินาที), checksum · sequence number เริ่มที่ `0x80000001` และเพิ่มขึ้นทุกครั้งที่ออก LSA ใหม่ ตัวเลขนี้คือเหตุผลที่ router รู้ได้ว่า LSA ที่เพิ่งรับมาเป็นของใหม่หรือของเก่าที่ตกค้างอยู่บน network

[^3]: **Dijkstra กับ priority queue** — ถ้าใช้ binary heap ความซับซ้อนคือ O((V+E) log V) ซึ่งมากพอสำหรับ area ที่มี router ไม่กี่ร้อยตัว · สิ่งที่ทำให้ OSPF ไม่ได้ใช้ Dijkstra ทุกครั้งที่ packet ผ่าน คือมันคำนวณเฉพาะตอน LSDB เปลี่ยน แล้วเก็บผลไว้ในตาราง — การ forward packet เป็นแค่การค้นตาราง (longest prefix match) ซึ่งเร็วมาก

[^4]: **ECMP** — เมื่อมีเส้นทางหลายเส้นที่ cost เท่ากัน OSPF ติดตั้งทุกเส้นและให้ kernel กระจาย flow ตาม hash ของ header (ปกติ 5-tuple: source/dest IP, source/dest port, protocol) ผลข้างเคียงที่ต้องรู้: packet ใน connection เดียวจะไปทางเดิมเสมอ (ดีต่อการเรียงลำดับ) แต่ connection ใหม่ ๆ อาจไปคนละทาง ทำให้ debug ยากขึ้นเมื่อปัญหาอยู่ที่เส้นทางใดเส้นทางหนึ่ง

[^5]: **network namespace** — การแยก network stack (interface, routing table, ARP table, firewall, port) ออกจากกันใน kernel เดียวกัน ใช้ `ip netns add` สร้าง และ `ip netns exec <ชื่อ> <คำสั่ง>` เพื่อรันคำสั่งข้างใน — เป็นกลไกเดียวกับที่ container ใช้ · ในบทนี้เราใช้มันเพื่อสร้าง "router สามเครื่อง" บนเครื่องเดียว โดยไม่กระทบ network ของเครื่องจริง

[^6]: **สูตร cost ของ OSPF** — RFC 2328 กำหนดแค่ว่า cost ของ interface ต้องมากกว่า 0 และเป็นค่าที่ผู้ดูแลตั้งได้ ส่วนสูตร `reference bandwidth ÷ interface bandwidth` เป็นธรรมเนียมที่ผู้ผลิตส่วนใหญ่ทำตาม โดย reference เริ่มต้น 100 Mbps · ปัญหาที่พบบ่อยในงานจริงคือ network ที่มีลิงก์ 10 Gbps ขึ้นไป: ทุกเส้นได้ cost 1 เท่ากันหมด จนไม่มีความหมาย ทางแก้คือเพิ่ม reference bandwidth ให้สูงกว่าลิงก์เร็วสุด (เช่นตั้งเป็น 10 Gbps) **ทั้ง network** — ตั้งไม่เท่ากันที่ใดที่หนึ่งคือการสร้างเส้นทางประหลาดทั้งโดเมน

[^7]: **OSPFv3 (RFC 5340, 2008)** — เวอร์ชันของ OSPF สำหรับ IPv6 กลไกหลัก (flooding, DR election, area, SPF) เหมือนเดิม แต่เปลี่ยนหลายอย่างตามธรรมชาติของ IPv6: ทำงานแบบ per-link ไม่ใช่ per-subnet, เอา address semantics ออกจาก LSA (address ไปอยู่ใน body), เพิ่ม flooding scope ของ LSA, และ **เอา authentication ออกจากโปรโตคอลไปใช้ IPsec (AH/ESP)** แทน · เอกสารนี้มาแทน RFC 2740 และมี RFC อื่นมาปรับปรุงต่อ (เช่น RFC 8362 เรื่อง LSA extensibility)
