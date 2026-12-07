---
title: "BGP: ทำไม internet ถึง 'เลือกทาง' — autonomous system, path vector และวันที่ router ทั่วโลกเชื่อเส้นทางปลอม (ตอนที่ 19)"
date: 2026-12-07
tags: [network, bgp, routing, autonomous-system, path-vector, rpki, golang, linux]
description: "ตอนที่แล้ว OSPF ทำให้ router ในองค์กรเดียวเห็นแผนที่เดียวกันได้ — แต่ internet ไม่ได้มีเจ้าของคนเดียว มันคือ ~80,000 AS ที่ต่างฝ่ายต่างบริหารเส้นทางของตัวเองและไม่ไว้ใจกัน บทนี้คือ BGP: path vector ที่ประกาศเส้นทางทั้งเส้น (AS_PATH) แทนที่จะถือแผนที่ทั้งโลก, ทำไม internet 'เลือกทาง' ด้วย policy ไม่ใช่ shortest path, วิธีที่เส้นทางปลอม (hijack) หลอก router ทั่วโลกได้จริง แล้ว RPKI ปิดช่องนั้นยังไง ลงมือจริงด้วย bird2 ห้า namespace หลาย AS — prepend, LOCAL_PREF, MED, hijack แล้วเปิด ROA ให้ router drop เส้นทางปลอม — และเขียน BGP message codec ใน Go ที่ต่อ TCP 179 ไปหา bird จริง ๆ แล้วถอด UPDATE กลับมาทีละ attribute"
---

> 📅 เขียนเมื่อ: 7 ธันวาคม 2026 (เวลาไทย, UTC+7)
>
> **เครื่องที่รันบทนี้:** Raspberry Pi 5, Debian GNU/Linux 13 (trixie), kernel `6.18.60+rpt-rpi-2712`, aarch64 · Go `1.24.4` · bird2 `2.17.6` · iproute2 `6.15.0` (บรรทัดเวอร์ชันด้านล่างดึงจาก `out/00_env.txt` ในรอบรันเดียวกัน)
>
> ตัวเลขที่**วัดได้**ในบทมาจากไฟล์ใน `out/` ที่สร้างด้วย `bash run_all.sh` ทั้งหมด — แล็บทั้งห้องสร้างใหม่ได้ด้วย `lab.sh` (network namespace + bird2 หลาย AS) และถูกรื้อทิ้งเมื่อจบสคริปต์
>
> 🛡️ **ขอบเขตของเดโม:** router ทั้งหมดในบทนี้เป็น network namespace บนเครื่องเราเอง (`ep19-r1`, `ep19-r2`, `ep19-r3`, `ep19-h`, `ep19-g`) ที่ต่อกันด้วย veth — ไม่มี traffic ออกนอกเครื่อง ไม่มีการสแกนหรือดัก packet ของใคร · การรัน bird2 เป็น root อยู่ใน namespace เหล่านั้น ไม่ได้แตะ routing table ของเครื่องจริง · การจำลอง hijack (ประกาศ prefix ที่ไม่ใช่ของตัวเอง) ทำในแล็บปิดของเราเท่านั้น **ห้ามทำกับ network จริงโดยเด็ดขาด** — นี่คือการโจมตีที่ผิดกฎหมายในโลกจริง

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

## 0. ตั๋วที่เขียนว่า "internet ล่มเฉพาะของเรา"

ตั๋วจากทีม support: "ตั้งแต่เช้าลูกค้าภายนอกเข้าบริการเราไม่ได้ แต่ในออฟฟิศเข้าได้ปกติ — เช็ค firewall แล้วไม่พบอะไรเปลี่ยน"

อาการแบบนี้ใน [ตอนที่ 18](/blog/post.html?slug=2026-12-01-network-18-ospf-interior-routing) ตอบด้วย OSPF: ลิงก์ภายในล่มแล้ว route ไม่เปลี่ยน แต่ตั๋วนี้**ภายนอก**เข้าบริการเราไม่ได้ ทั้งที่ firewall เราไม่เปลี่ยนอะไรเลย — ปัญหาไม่ได้อยู่ที่ network ของเรา แต่อยู่ที่**เส้นทางที่คนอื่นใช้เดินมาหาเรา** ซึ่งเราไม่ได้เป็นคนตั้ง

ใน [ตอนที่ 17](/blog/post.html?slug=2026-11-27-network-17-routing-basics-icmp) กับ [ตอนที่ 18](/blog/post.html?slug=2026-12-01-network-18-ospf-interior-routing) เราทำ routing **ภายใน**องค์กร: static route ที่คนพิมพ์เอง แล้ว OSPF ที่ให้ router คุยกันเองภายในบ้านหลังเดียว OSPF เก่งมากที่บ้านเดียว — router ทุกตัวถือแผนที่เดียวกัน (LSDB) แล้วรัน Dijkstra หาเส้นทางสั้นสุด

แต่ internet ไม่ใช่บ้านหลังเดียว มันคือ **network ของ network**:

- มีประมาณ **80,000 AS** (autonomous system — กลุ่ม network ที่บริหารโดยองค์กรเดียว) และ **ราว 1.1 ล้าน prefix** ประกาศอยู่ในตาราง routing ของ internet ทั่วโลก (ตัวเลขจาก CIDR Report วันที่ 7 ธันวาคม 2026: `80108` AS, `1092714` prefix)
- แต่ละ AS มีเจ้าของคนละราย ไม่มีใครไว้ใจใคร และ**ไม่มีใครอยากให้คนอื่นกำหนดเส้นทางของตัวเอง**
- การเลือกเส้นทางบน internet **ไม่ใช่ shortest path** — มันคือ **policy** (ใครจ่ายใคร ใครเป็นลูกค้าใคร มีสัญญาอะไรกัน)

ถ้าเราเอา OSPF ไปรันทั้ง internet มันจะพังทันทีด้วยเหตุผลสามข้อ:

1. **state explosion** — LSDB ต้องเก็บ topology ทั้งโลก (80,000 จุดและอีกเป็นล้านเส้น) ไม่มี router ตัวไหนรับไหว
2. **ไม่มี policy** — OSPF หาเส้นทางสั้นสุดโดยไม่สนใจว่า "เส้นนี้ผ่านคู่แข่ง" หรือ "เส้นนี้ต้องจ่ายเงินแพง" — internet ต้องเลือกตามสัญญาธุรกิจ ไม่ใช่ตาม cost ของลิงก์
3. **ไม่มี administrative boundary** — OSPF flood topology ของตัวเองไปให้ทุกคนในโดเมน ถ้าโดเมนคือทั้งโลก นั่นแปลว่าคุณยอมเปิดแผนที่ network ของบริษัทให้คู่แข่งดู

คำตอบของ internet คือ **BGP (Border Gateway Protocol)** — โปรโตคอลที่รันที่**ขอบ (border)** ระหว่าง AS ไม่ใช่ภายใน AS และแนวคิดหลักของมันไม่ใช่ "ถือแผนที่" แต่คือ **path vector**: แต่ละ AS ประกาศแค่ "ฉันไปหา prefix พวกนี้ได้ และเส้นทางคือ ฉัน → A → B → C" — ประกาศ**เส้นทางทั้งเส้น**แทนการถือ topology ทั้งโลก

![internet คือ network ของ network: AS หลายเจ้าที่ต่างบริหารเส้นทางของตัวเอง แล้วคุยกันด้วย BGP](/assets/diagrams/net19-01-internet-of-networks.svg)

---

## 1. AS (autonomous system) — หน่วยของ internet

**AS (autonomous system)** คือกลุ่มของ prefix (และ router) ที่อยู่ภายใต้การบริหารขององค์กรเดียว และมีนโยบาย routing **ภายนอก** ไปในทางเดียวกัน — คำว่า "autonomous" บอกว่าเจ้าของ AS ตัดสินใจเองได้ว่าจะประกาศอะไร รับอะไร ส่งต่ออะไร ไม่ต้องขอใคร

ทุก AS มี **ASN (AS number)** ประจำตัว ใช้ระบุตัวตนบน internet เหมือนเลขทะเบียนบริษัท:

- ASN เดิมเป็นเลข **16 บิต** (0–65535) เพราะช่อง AS ใน BGP message กว้าง 2 ไบต์ (RFC 4271 §4.2) — เมื่อใกล้หมด จึงขยายเป็น **4 ไบต์** ตาม **RFC 6793 (ธันวาคม 2012)** ซึ่ง obsoletes RFC 4893 (พ.ค. 2007)
- **public ASN** = เลขที่ขอจาก RIR (องค์กรจัดสรรเลข IP/AS ประจำภูมิภาค) ใช้บน internet จริง เช่น **AS15169 = Google**, **AS13335 = Cloudflare** (ยืนยันจาก RIPEstat วันที่ 7 ธันวาคม 2026)
- **private ASN** = เลขสำหรับใช้ภายใน/แล็บ ไม่ประกาศออก internet: ช่วง `64512`–`65534` (2 ไบต์) และ `4200000000`–`4294967294` (4 ไบต์, RFC 6996)

แล็บของบทนี้ใช้ private ASN ทั้งหมด: `65001`, `65002`, `65003`, `65099` — โดยโปรแกรม Go ต่อเข้ามาเป็น iBGP observer **ภายใน AS65002** (เลข `65010` ที่เห็นใน §9 เป็นแค่ค่าทดสอบของ codec ไม่ใช่ AS ที่ใช้ในแล็บ) — ตรงกับผังนี้:

```text
R1 (AS65001, owns 10.19.10.0/24) --- l12  (MED 200) --- R2 (AS65002)
R1 (AS65001)                     --- l12b (MED 50)  --- R2 (AS65002)
R1 (AS65001)                     --- l13            --- R3 (AS65003, owns 10.19.30.0/24)
R2 (AS65002)                     --- l23            --- R3 (AS65003)
R2 (AS65002)                     --- l2h            --- H  (AS65099, hijacker)
R2 (AS65002)                     --- l2g            --- G  (AS65002, Go peer / iBGP)
```

(MED คือค่า preference ที่จะอธิบายใน §8.3 — ตอนนี้แค่รู้ว่าสองลิงก์นี้ตั้งไม่เท่ากัน)

อ่านผังจากล่างขึ้นบน: AS65001 กับ AS65003 เป็น **customer** (ลูกค้า) ของ AS65002 ซึ่งเป็น **transit** (ผู้ส่งต่อ) — ลูกค้าจ่ายเงินให้ transit เพื่อได้เส้นทางไปยังส่วนที่เหลือของ internet ส่วน AS65099 คือ **hijacker** ที่จะได้ลงมือใน §8.4[^1]

คำว่า **transit** / **customer** / **peer** คือสามความสัมพันธ์พื้นฐานบน internet ที่กำหนดว่าเส้นทางไหลยังไง:

- **customer → provider** — ลูกค้าจ่ายเงิน provider เพื่อให้ provider ส่ง traffic ของลูกค้าไปทั้งโลก (และกลับ)
- **peer กับ peer** — สอง AS ใหญ่พอ ๆ กัน แลก traffic กันฟรี (ต่างฝ่ายต่างได้ประโยชน์ ไม่มีใครจ่ายใคร)
- **transit** — AS ที่รับจ้างส่งต่อ traffic ให้คนอื่น

บทเรียนสำคัญของ internet: **เงินเป็นตัวกำหนดเส้นทาง** ไม่ใช่ระยะทางหรือความเร็วลิงก์

---

## 2. path vector — ประกาศเส้นทางทั้งเส้น

หัวใจของ BGP ที่ทำให้มันขยายได้ถึง 80,000 AS คือแนวคิด **path vector** — ต่างจากสองอย่างที่เราเรียนมาแล้ว:

- **distance-vector** (RIP) — router บอกเพื่อนบ้านแค่ว่า "ไปปลายทางนู่นไกล X hop" ไม่รู้ว่าเส้นทางจริงผ่านใคร
- **link-state** (OSPF, ตอน 18) — ทุก router ถือแผนที่ทั้งใบ (LSDB) แล้วคำนวณเอง — ขยายไม่ไหวเพราะทุกคนต้องรู้ topology ทั้งหมด
- **path vector** (BGP) — router ประกาศ **เส้นทางทั้งเส้น** ไปพร้อม prefix: "prefix 10.19.10.0/24 มาหาฉันได้ เส้นทางคือ 65001" แล้วใครที่รับไปส่งต่อก็**เติมเลข AS ตัวเองต่อท้าย** — ลูกโซ่นี้ชื่อ **AS_PATH**

ดูของจริงในแล็บ: r3 เห็น 10.19.10.0/24 ได้สองทาง (direct จาก r1 ผ่าน l13 กับอ้อมผ่าน r2) และแต่ละทางมี AS_PATH ของตัวเอง:

```text
--- r3: birdc show route all for 10.19.10.0/24 (สองเส้นทาง: direct vs ผ่าน r2)
BIRD 2.17.6 ready.
Table master4:
10.19.10.0/24        unicast [to_r1_l13] * (100) [AS65001i]
	via 10.19.13.1 on l13
	Type: BGP univ
	BGP.origin: IGP
	BGP.as_path: 65001
	BGP.next_hop: 10.19.13.1
	BGP.local_pref: 100
                     unicast [to_r2_l23] (100) [AS65001i]
	via 10.19.23.1 on l23
	Type: BGP univ
	BGP.origin: IGP
	BGP.as_path: 65002 65001
	BGP.next_hop: 10.19.23.1
	BGP.local_pref: 100
```

อ่านสองบรรทัดที่ `BGP.as_path`:

- ทาง direct: `65001` — r3 ต่อตรงกับ r1 (AS65001) เลย
- ทางอ้อม: `65002 65001` — ผ่าน r2 (AS65002) ก่อน แล้วถึง r1

เครื่องหมาย `*` บนบรรทัด `[to_r1_l13] *` คือ route ที่ r3 **เลือก** — และมันเลือกทาง direct เพราะ AS_PATH `65001` (ยาว 1) สั้นกว่า `65002 65001` (ยาว 2) นี่คือ rule ข้อที่สามของ BGP decision process (§5)

ส่วนอีกสาม field ที่โผล่ในบล็อก (`origin`, `next_hop`, `local_pref`) ยังไม่ต้องสนใจตอนนี้ — เราจะกลับมาอธิบายทีละตัวใน §4 และ §5

**loop prevention ฟรีจาก AS_PATH** — นี่คือจุดที่ฉลาดที่สุดของ path vector: เมื่อ router เห็น prefix กลับมาพร้อม AS_PATH ที่มี**เลข AS ของตัวเองอยู่ข้างใน** มันรู้ทันทีว่าเส้นทางนี้วนกลับมา จึงทิ้งไปเลย ไม่ต้องมีกลไกแยก (เทียบกับ RIP ที่ต้องใช้ hop-count limit กัน count-to-infinity)[^4]

ข้อสรุปว่าทำไม path vector สเกล: router BGP **ไม่ต้องรู้ topology ทั้งโลก** มันรู้แค่ "เส้นทางที่เพื่อนบ้านประกาศมาให้" ซึ่งมีจำนวนเท่ากับ prefix ที่เพื่อนถือ — ไม่ใช่ topology ทั้งกราฟ นี่คือความต่างเชิงปริมาณระหว่าง "แผนที่ทั้งใบ" กับ "ป้ายบอกทางที่เพื่อนส่งมา"

![path vector: ประกาศเส้นทางทั้งเส้น แล้ว loop ถูกตัดเพราะ AS เจอเลขตัวเองในเส้นทาง](/assets/diagrams/net19-03-aspath-path-vector.svg)

---

## 3. eBGP vs iBGP — ขอบนอกกับข้างใน

BGP มีสองหน้าตาที่สับสนง่าย เพราะใช้โปรโตคอลเดียวกันแต่กฎต่างกัน:

- **eBGP** — session ระหว่าง router ที่อยู่**คนละ AS** (ข้ามขอบ) ใช้เชื่อม internet เข้าด้วยกัน
- **iBGP** — session ระหว่าง router ใน **AS เดียวกัน** ใช้กระจาย route ที่เรียนมาจากภายนอกให้ทุกตัวในบ้าน

ความต่างที่สำคัญสี่ข้อ (ทุกข้อจะโผล่ในแล็บจริง):

| ประเด็น | eBGP | iBGP |
|---|---|---|
| AS ของสองฝั่ง | ต่างกัน | เหมือนกัน |
| NEXT_HOP | **เปลี่ยน** เป็น address ของตัวที่ประกาศ | **คงเดิม** (address ของ AS ต้นทาง) |
| LOCAL_PREF | **ไม่ส่ง** (ใช้ใน AS เท่านั้น) | **ส่ง** และใช้ตัดสิน |
| TTL ของ session | ค่าเริ่มต้น TTL 1 (ต่อตรง) | TTL มากกว่า 1 (ผ่าน router ภายในได้) |

และ iBGP มีกฎ **full mesh** (หรือ route reflector): router iBGP **ไม่ส่งต่อ** route ที่เรียนมาจาก iBGP ให้ iBGP ตัวอื่น — กัน loop ภายใน (เทียบกับ split horizon)[^2]

ข้อ TTL 1 ของ eBGP มีเหตุผลด้านความปลอดภัย: session eBGP ต้องมาจาก router ที่ต่อตรงจริง ๆ เท่านั้น (กันคนส่ง packet ปลอมมาจากไกล)

ข้อ NEXT_HOP นี่สำคัญมากและจะเห็นชัดใน §8 ตอน Go ต่อ iBGP เข้าไปหา bird — NEXT_HOP ที่ได้จะ**ไม่ใช่** address ของ r2 แต่เป็น `10.19.14.1` (address ของ r1) เพราะ iBGP ไม่แก้ NEXT_HOP

---

## 4. BGP ทำงานยังไงจริง ๆ — TCP 179, state machine และ message 4 ชนิด

ต่างจาก OSPF ที่วิ่งบน IP ตรง ๆ BGP วิ่งบน **TCP port 179** — มันยืม TCP มารับประกันความน่าเชื่อถือ (delivery + ordering) ให้ แล้วโฟกัสแค่เรื่อง routing ไม่ต้องเขียน retransmission เอง

เพราะใช้ TCP session จึงมี **state machine (FSM)** กำกับ ตาม RFC 4271 §8 ไล่จาก:

**Idle → Connect → Active → OpenSent → OpenConfirm → Established**

- **Idle** — ยังไม่เริ่ม
- **Connect** — พยายามต่อ TCP อยู่ (รอ accept)
- **Active** — ต่อไม่สำเร็จ กำลังลองใหม่ (ในแล็บนี้จะเห็น `go_peer` อยู่ที่ Active ก่อนที่โปรแกรม Go จะต่อเข้ามา)
- **OpenSent** — ส่ง OPEN ไปแล้ว รอ OPEN ตอบ
- **OpenConfirm** — แลก OPEN กันแล้ว กำลังยืนยันด้วย KEEPALIVE
- **Established** — คุยกันได้เต็มรูปแบบ แลก UPDATE ได้

message มี 4 ชนิด (RFC 4271 §4.1):

- **OPEN** (type 1) — เปิด session: เลขเวอร์ชัน (4), AS ของตัวเอง, hold time, BGP identifier
- **KEEPALIVE** (type 4) — "ฉันยังอยู่": RFC 4271 §10 แนะนำ HoldTime 90 วินาที และ KEEPALIVE ทุก 1/3 ของ HoldTime (30 วินาที) — แต่ implementation ตั้งค่าเริ่มต้นเองได้: Cisco ใช้ 180/60 ส่วน bird2 ที่ใช้ในแล็บนี้ตั้ง 240/80 (เห็นในผลรัน §8.6) · หัวใจคือ ถ้าไม่เห็น KEEPALIVE จากเพื่อนจนครบ HoldTime ถือว่า session ตาย
- **UPDATE** (type 2) — ประกาศ route ใหม่ / ถอน route เก่า
- **NOTIFICATION** (type 3) — ปิด session พร้อมรหัส error

ทุก message มี **header 19 ไบต์** เดียวกัน: marker 16 ไบต์ (เป็น 0xFF ทั้งหมด — มรดกจาก BGP รุ่นแรกที่ใช้ยืนยันตัวตน) + length 2 ไบต์ + type 1 ไบต์:

```go
func encodeHeader(t msgType, bodyLen int) []byte {
	h := make([]byte, headerLen)
	for i := range h[:markerLen] {
		h[i] = 0xff
	}
	binary.BigEndian.PutUint16(h[markerLen:markerLen+2], uint16(headerLen+bodyLen))
	h[markerLen+2] = byte(t)
	return h
}
```

(`parseHeader` ทำทางกลับกัน: อ่าน 19 ไบต์ ตรวจ marker ว่าเป็น 0xFF ทั้ง 16 ไบต์ แล้วดึง length กับ type ออกมา — ถ้าไม่ใช่ 0xFF แสดงว่าไม่ใช่ stream ของ BGP)

ใน **UPDATE** ส่วนที่สำคัญที่สุดคือ **path attributes** (รายละเอียดของ route) แต่ละตัวเป็น TLV (type–length–value): flags 1 ไบต์ + type 1 ไบต์ + length 1–2 ไบต์ + value ตัวหลักที่เราจะเจอในแล็บ:

| Type | ชื่อ | บอกอะไร | ส่งข้าม eBGP ไหม |
|---|---|---|---|
| 1 | ORIGIN | route นี้มาจากไหน (IGP/EGP/INCOMPLETE) | ใช่ |
| 2 | AS_PATH | เส้นทางทั้งเส้น | ใช่ |
| 3 | NEXT_HOP | ปลายทางต่อไปคือ IP อะไร | ใช่ (แต่ถูกเขียนใหม่) |
| 4 | MED | "ฉันอยากให้เพื่อนเลือกทางนี้" | ใช่ (เฉพาะ AS เดียวกัน) |
| 5 | LOCAL_PREF | "ในบ้านเราเลือกทางนี้" | **ไม่** (iBGP เท่านั้น) |
| 6 | ATOMIC_AGGREGATE | route ถูกสรุปมา | ใช่ |
| 7 | AGGREGATOR | ใครเป็นคนสรุป | ใช่ |
| 17 | AS4_PATH | AS_PATH แบบ 4 ไบต์ (RFC 6793) | ใช่ |

ตัว decoder ใน Go ที่เราจะเขียนจะอ่าน TLV เหล่านี้กลับมาเป็นฟิลด์ — ดูโค้ดเต็มใน §9

---

## 5. ทำไม internet "เลือกทาง" — decision process

เมื่อ router มีหลายทางไป prefix เดียวกัน (แบบ r3 ใน §2) มันเลือกทางเดียวโดยไล่กฎตามลำดับ กฎนี้**ไม่ได้เขียนเป็นข้อบังคับใน RFC 4271** — RFC บอกแค่ว่าผลลัพธ์ต้อง deterministic (ตัดสินได้แน่นอน ไม่แกว่ง) ส่วนลำดับนี้เป็นของ Cisco ซึ่ง vendor ส่วนใหญ่ทำตาม[^5] ลำดับคือ:

![BGP เลือกเส้นทางยังไง — ลำดับที่ vendor ส่วนใหญ่ใช้](/assets/diagrams/net19-02-bgp-decision-process.svg)

สามข้อที่บทนี้ทดลองจริงคือ LOCAL_PREF (ข้อ 1), AS_PATH (ข้อ 3) และ MED (ข้อ 5):

1. **LOCAL_PREF สูงสุด** — "ในบ้านเรา ชอบทางนี้ที่สุด" ตั้งเองใน AS เพื่อบอกทุกระบบว่าควรออกทางไหน
2. **locally originated** — route ที่ตัวเองเป็นเจ้าของ (NEXT_HOP = 0.0.0.0) ชนะ route ที่เรียนมาจากคนอื่น
3. **AS_PATH สั้นสุด** — path vector เดิม ๆ: ผ่าน AS น้อยกว่าชนะ
4. **ORIGIN ต่ำสุด** — IGP (0) ดีกว่า EGP (1) ดีกว่า INCOMPLETE (2)
5. **MED ต่ำสุด** — เพื่อนบ้านบอก "ฉันอยากให้เธอใช้ทางนี้" (ค่าที่ r1 ส่งให้ r2 ใน §8)
6. **eBGP ก่อน iBGP** — ทางจากภายนอกดีกว่าทางจากในบ้าน
7. **IGP metric ต่ำสุด** — ไปหา NEXT_HOP ใกล้แค่ไหน (ใช้ OSPF/IGP ภายใน)
8. **route เก่าสุด** (เฉพาะ eBGP) — เสถียรกว่า
9. **router ID ต่ำสุด** — tie-break
10. **neighbor address ต่ำสุด** — tie-break สุดท้าย

LOCAL_PREF, AS_PATH และ MED (ข้อ 1, 3, 5) คือสิ่งที่คนตั้ง **policy** ปรับได้ — ส่วนข้อ 2 (locally originated) กับข้อ 4 (ORIGIN) ไม่ใช่ปุ่มที่คนหมุน นี่คือคำตอบของคำถาม "ทำไม internet เลือกทางแบบนี้": เพราะ **policy ถูกตัดสินก่อน topology** (LOCAL_PREF, AS_PATH, MED ล้วนเป็นของที่ตั้งได้)

มีทฤษฎีที่อธิบายว่า internet ที่ "มีเหตุผล" ควรหน้าตายังไง เรียกว่า **valley-free routing** (Gao–Rexford): traffic ควรไหลขึ้น (customer → provider) แล้วไหลลง (provider → customer) หรือแลกตรง ๆ (peer) — **ไม่ควร** "ข้ามหุบเขา" (customer → provider → peer → provider → customer) เพราะนั่นแปลว่ามีคนยอมส่ง traffic ให้คนอื่นฟรีโดยไม่ได้ค่าตอบแทน[^6]

---

## 6. ของจริงที่พังเพราะ BGP

BGP ไม่มีการพิสูจน์ตัวตนของ route — router เชื่อเพื่อนบ้านโดยปริยาย ดังนั้น "ประกาศ prefix ที่ไม่ใช่ของตัวเอง" แล้วคนอื่นเชื่อ จึงเกิดขึ้นจริงซ้ำแล้วซ้ำเล่า:

**6.1 Pakistan Telecom ตัด YouTube ทั้งโลก (กุมภาพันธ์ 2008)** — รัฐบาลปากีสถานสั่งปิด YouTube ภายในประเทศ AS17557 (Pakistan Telecom) ทำโดยประกาศ **more-specific prefix** (`208.65.153.0/24` — แคบกว่า `/22` ที่ YouTube ประกาศเอง) ขึ้นไปยัง PCCW ผู้ให้บริการของมัน แล้ว PCCW ดันส่งต่อให้ทั้งโลก — ผลคือ traffic ของ YouTube ทั่วโลกถูกดูดไปยังปากีสถานแล้วถูกทิ้ง ประมาณ 2 ชั่วโมง นี่คือตัวอย่างคลาสสิกของ **more-specific hijack**: prefix ที่แคบกว่าชนะเสมอ (longest prefix match จากตอน 17)

**6.2 Verizon + BGP optimizer ล่ม Cloudflare (มิถุนายน 2019)** — บริษัทเล็กในเพนซิลเวเนีย (AS396531) ใช้เครื่องมือ "BGP optimizer" ที่แตก prefix ใหญ่เป็นชิ้นเล็ก (more-specific) เพื่อโหลดบาลานซ์ แล้วชิ้นพวกนั้นดัน**รั่ว**ไปถึง Verizon (AS701) ซึ่งส่งต่อให้ทั้งโลก — Cloudflare รายงานว่า route ของตัวเองอย่าง `104.20.0.0/20` ถูกตัดเป็น `/21` สองชิ้น แล้ว traffic จำนวนมหาศาลถูกดูดไปยังถนนเส้นเล็กในเพนซิลเวเนีย ล่มเป็นวงกว้าง

**6.3 Facebook ถอน route ตัวเอง (ตุลาคม 2021)** — ตรงข้ามกับ hijack: Facebook ประกาศ **withdrawal** (ถอน route) ของ prefix ที่โฮสต์ DNS server ของตัวเองทั้งหมดโดยไม่ได้ตั้งใจ ระหว่าง maintenance — ผลคือ facebook.com แก้ชื่อไม่ได้เลยทั้งโลก ~6 ชั่วโมง แม้แต่ตึกออฟฟิศที่ใช้บัตรผ่านอิเล็กทรอนิกส์ก็พังเพราะระบบพึ่งพา DNS ภายใน[^7]

ทั้งสามเหตุการณ์มีแกนเดียวกัน: **BGP เชื่อประกาศของเพื่อนบ้านโดยไม่ตรวจว่าเป็นของจริงหรือไม่** — เป็นช่องที่ทั้ง "ผิดพลาด" และ "ตั้งใจโจมตี" ใช้ได้เหมือนกัน และนั่นนำไปสู่หัวข้อถัดไป: จะปิดช่องนี้ยังไง

---

## 7. การป้องกัน — RPKI, prefix filter และหลัก "default reject"

**7.1 RPKI / ROV (Route Origin Validation)** — ระบบที่ผูก prefix กับ ASN ด้วยใบรับรองดิจิทัล (RFC 6480) เจ้าของ prefix สร้าง **ROA (Route Origin Authorization)** เช่น "prefix 10.19.10.0/24 อนุญาตให้ AS65001 ประกาศได้เท่านั้น" แล้ว router ตรวจ route ที่รับมาว่า origin ตรงกับ ROA หรือไม่ ผลเป็นสามค่า: **VALID** (ตรง) / **INVALID** (ขัด) / **UNKNOWN** (ไม่มี ROA) — router ที่เปิด ROV จะทิ้งเฉพาะ INVALID (RFC 6811)

ข้อจำกัดที่ต้องพูดตรง ๆ: RPKI ป้องกัน **origin hijack** (คนอื่นแอบประกาศ prefix ของเรา) ได้ แต่**ไม่ป้องกัน** path manipulation (การโกหกเรื่อง AS_PATH) หรือ route leak ที่ origin ถูกต้อง และ adoption ยังไม่ 100% — ไซต์ isbgpsafeyet.com (Cloudflare) ยังตอบคำถาม "BGP ปลอดภัยหรือยัง" ว่า **ยัง** — กล่าวคือ ยังมีผู้ให้บริการ transit หลายรายที่ยังไม่เปิด ROV (สถานะรายผู้ให้บริการดูได้แบบตามเวลาจริงที่ isbgpsafeyet.com) ณ ปลายปี 2026 ก็ตาม

**7.2 prefix filter / max-prefix** — กันที่ต้นเหตุ: ตั้ง filter ให้รับเฉพาะ prefix ที่เพื่อนบ้านควรประกาศ (ลูกค้ารับแค่ prefix ของลูกค้า) และตั้ง **max-prefix** ให้ตัด session อัตโนมัติถ้าเพื่อนประกาศเกินจำนวนที่ควร

**7.3 RFC 8212 (2017)** — เปลี่ยนค่าเริ่มต้นของ BGP จาก "รับทุกอย่าง" เป็น **default reject** — ถ้าไม่ตั้ง filter ไว้ จะไม่รับ route ใดเลยจาก eBGP (นี่คือสิ่งที่ RFC ยอมรับว่า "มาตรฐานเดิมปลอดภัยไม่พอ")

**7.4 BGP Roles + OTC (RFC 9234, 2022)** — ให้ config ระบุบทบาทของเพื่อนบ้าน (provider/customer/peer/RS) แล้วใช้ **OTC (Only-To-Customer)** attribute กัน route leak: route ที่ควรไปหาแค่ customer จะถูกทิ้งถ้าเจอที่ provider/peer

**7.5 MANRS** — ข้อตกลงร่วมของกลุ่มผู้ให้บริการ (Mutually Agreed Norms for Routing Security) ที่สมาชิกสัญญาว่าจะ filter, กัน spoofing, พิสูจน์ตัวตน และเปิด ROV — ไม่ใช่โปรโตคอล แต่เป็น "คำมั่นสัญญา" ของอุตสาหกรรม

ทั้งหมดนี้สรุปได้สั้น ๆ ว่า: **อย่าเชื่อเพื่อนบ้านโดยปริยาย** — ตั้ง filter, ตรวจ origin, และจำกัดจำนวน prefix ที่ยอมรับ

---

## 8. ลงมือทำ — แล็บ BGP ห้า namespace

`lab.sh` สร้างห้า namespace[^3] ต่อกันด้วย veth หกเส้น แล้วสตาร์ท bird2 (implementation BGP แบบ open source)[^8] หนึ่งตัวต่อ AS — ยกเว้น `g` ที่ไม่รัน bird แต่รอโปรแกรม Go ต่อเข้ามา:

```bash
sudo apt-get install -y bird2     # ครั้งเดียว
sudo bash lab.sh up               # สร้าง ns + สตาร์ท bird สี่ตัว
```

config ของ r1 ที่ `lab.sh` สร้างให้ (สังเกต MED ที่ตั้งต่างกันสองลิงก์ — จะอธิบายใน §8.3):

```text
router id 10.19.0.1;
protocol device {}
protocol direct { interface "dst0"; ipv4 { import all; }; }

protocol bgp to_r2_l12 {
  local as 65001;
  neighbor 10.19.12.2 as 65002;
  ipv4 {
    import all;
    export filter { bgp_med = 200; accept; };
  };
}
protocol bgp to_r2_l12b {
  local as 65001;
  neighbor 10.19.14.2 as 65002;
  ipv4 {
    import all;
    export filter { bgp_med = 50; accept; };
  };
}
protocol bgp to_r3_l13 {
  local as 65001;
  neighbor 10.19.13.2 as 65003;
  ipv4 {
    import all;
    export filter { accept; };
  };
}
```

(`dst0` คือ dummy interface ที่ถือ `10.19.10.0/24` ไว้ — ต่อยอดจาก ep18; `protocol direct` บอก bird ว่า prefix นี้ต่อตรงกับตัวมัน จึงเป็นผู้ประกาศ)

และ config ของ r2 เฉพาะส่วน `go_peer` — session iBGP ที่รอโปรแกรม Go ต่อเข้ามา (r2 จริง ๆ มี eBGP ไปหา r1/r3/h อีกสี่ session แต่ทั้งหมดหน้าตาเหมือน `to_r1_l12` ของ r1 ด้านบน ต่างแค่ neighbor):

```text
protocol bgp go_peer {
  local as 65002;
  neighbor 10.19.24.1 as 65002;
  ipv4 { import none; export all; };
}
```

### 8.1 path vector กับ AS_PATH — r3 เห็นสองทางแล้วเลือกทางสั้น

พอ converge แล้ว r3 เห็น 10.19.10.0/24 ได้สองทาง — ผลรันเต็มดูได้ใน §2 (บรรทัด `BGP.as_path` สองบรรทัด) ส่วนนี่คือมุม compact ของ r2 ที่เห็น AS_PATH ในรูป `[AS65001i]` (ตัว `i` = ORIGIN เป็น IGP):

```text
--- r2: birdc show route (มุม compact ดู AS_PATH ว่า [AS65001i])
10.19.10.0/24        unicast [to_r1_l12b] * (100) [AS65001i]
10.19.30.0/24        unicast [to_r3_l23] * (100) [AS65003i]
```

### 8.2 prepend — ทำให้เพื่อนเลี่ยงทางที่เราไม่อยากให้ใช้

สมมติ r1 ไม่อยากให้ r3 ใช้ลิงก์ l13 (เพราะมันแคบ) r1 ก็ **prepend** AS ตัวเองซ้ำลงใน AS_PATH ที่ประกาศไปทาง l13 — เส้นทางจะดู "ยาว" ขึ้น:

```text
--- r3: show route all for 10.19.10.0/24 (หลัง prepend — best ย้ายมาทาง r2)
BIRD 2.17.6 ready.
Table master4:
10.19.10.0/24        unicast [to_r2_l23] * (100) [AS65001i]
	via 10.19.23.1 on l23
	Type: BGP univ
	BGP.origin: IGP
	BGP.as_path: 65002 65001
	BGP.next_hop: 10.19.23.1
	BGP.local_pref: 100
                     unicast [to_r1_l13] (100) [AS65001i]
	via 10.19.13.1 on l13
	Type: BGP univ
	BGP.origin: IGP
	BGP.as_path: 65001 65001 65001
	BGP.next_hop: 10.19.13.1
	BGP.local_pref: 100
```

ดู `BGP.as_path` ทาง direct เปลี่ยนจาก `65001` เป็น `65001 65001 65001` (ยาว 3) — ตอนนี้ r3 เลือกทางอ้อม `65002 65001` (ยาว 2) แทน เพราะ rule ข้อ 3 (AS_PATH สั้นสุด) prepend จึงเป็นวิธี "เข็น traffic ให้ไหลไปทางที่เราอยากให้ไหล" โดยไม่ต้องตัดลิงก์

### 8.3 LOCAL_PREF กับ MED — สองปุ่มที่ปรับได้

**LOCAL_PREF** ใช้ "บอกคนในบ้าน" ว่าชอบทางไหน (ตั้งที่ฝั่งรับ) — r3 ตั้ง LOCAL_PREF 200 ให้ route ที่มาจาก r2 แล้วดูผล:

```text
--- r3: show route all for 10.19.10.0/24 (หลัง LOCAL_PREF 200 — ชนะ AS_PATH ที่สั้นกว่า)
BIRD 2.17.6 ready.
Table master4:
10.19.10.0/24        unicast [to_r2_l23] * (100) [AS65001i]
	via 10.19.23.1 on l23
	Type: BGP univ
	BGP.origin: IGP
	BGP.as_path: 65002 65001
	BGP.next_hop: 10.19.23.1
	BGP.local_pref: 200
                     unicast [to_r1_l13] (100) [AS65001i]
	via 10.19.13.1 on l13
	Type: BGP univ
	BGP.origin: IGP
	BGP.as_path: 65001
	BGP.next_hop: 10.19.13.1
	BGP.local_pref: 100
```

ทางผ่าน r2 มี `BGP.local_pref: 200` ส่วนทาง direct มี `100` — r3 เลือกทางผ่าน r2 (เครื่องหมาย `*`) ทั้งที่ AS_PATH `65002 65001` ยาวกว่าทาง direct `65001` นี่คือข้อพิสูจน์ว่า **LOCAL_PREF ถูกตัดสินก่อน AS_PATH** (rule 1 ก่อน rule 3)

**MED** ใช้ "บอกเพื่อนบ้าน" ว่าชอบให้เขาใช้ลิงก์ไหนเข้าหาเรา (ตั้งที่ฝั่งส่ง) — r1 ตั้ง MED 200 บน l12 และ MED 50 บน l12b ตั้งแต่ baseline แล้ว:

```text
--- r2: birdc show route all for 10.19.10.0/24 (MED เลือก l12b)
BIRD 2.17.6 ready.
Table master4:
10.19.10.0/24        unicast [to_r1_l12b] * (100) [AS65001i]
	via 10.19.14.1 on l12b
	Type: BGP univ
	BGP.origin: IGP
	BGP.as_path: 65001
	BGP.next_hop: 10.19.14.1
	BGP.med: 50
	BGP.local_pref: 100
                     unicast [to_r1_l12] (100) [AS65001i]
	via 10.19.12.1 on l12
	Type: BGP univ
	BGP.origin: IGP
	BGP.as_path: 65001
	BGP.next_hop: 10.19.12.1
	BGP.med: 200
	BGP.local_pref: 100
                     unicast [to_r3_l23] (100) [AS65001i]
	via 10.19.23.2 on l23
	Type: BGP univ
	BGP.origin: IGP
	BGP.as_path: 65003 65001
	BGP.next_hop: 10.19.23.2
	BGP.local_pref: 100
```

r2 เห็น 10.19.10.0/24 จาก AS65001 ทั้งสองลิงก์ แต่เลือก l12b (`via 10.19.14.1` ที่มี `BGP.med: 50`) เพราะ MED ต่ำกว่า — ถ้าเราสลับ MED (ให้ลิงก์ l12 เป็น 50) แล้ว reconfigure ใหม่ best path จะย้ายไป l12 ทันที (`med_flip_nh=10.19.12.1` ใน `out/50_derived.txt` ซึ่ง `run_all.sh` ตรวจแล้วว่าเปลี่ยนจริง) — MED จึงเป็นปุ่ม "บอกเพื่อนว่าอยากให้เขาเข้าทางไหน" ต่างจาก LOCAL_PREF ที่เป็นปุ่ม "บอกคนในบ้านว่าอยากออกทางไหน"

### 8.4 hijack — ประกาศ prefix ที่ไม่ใช่ของตัวเอง แล้ว router เชื่อ

ทีนี้ AS65099 (h) ประกาศ `10.19.10.0/25` — **more-specific** ของ 10.19.10.0/24 ที่ r1 เป็นเจ้าของจริง (เหมือน Pakistan Telecom ใน §6.1) — แล้วดูว่า r2 กับ r3 เชื่อไหม:

```text
--- r2: show route all for 10.19.10.0/25 (รับ hijack จาก AS65099 — ไม่มี filter)
BIRD 2.17.6 ready.
Table master4:
10.19.10.0/25        unicast [to_h_l2h] * (100) [AS65099i]
	via 10.19.29.2 on l2h
	Type: BGP univ
	BGP.origin: IGP
	BGP.as_path: 65099
	BGP.next_hop: 10.19.29.2
	BGP.local_pref: 100
```

ทั้ง r2 และ r3 **เชื่อ** โดยไม่มีข้อกังขา — r2 เห็น AS_PATH `65099` และ r3 เห็น `65002 65099` (ผลรันเต็มของ r3 อยู่ใน `out/31_r3_hijack.txt`) ทั้งที่ prefix นี้ไม่ใช่ของ AS65099 เลย เพราะ BGP โดยค่าเริ่มต้นรับทุกอย่างที่เพื่อนบอก นี่คือ hijack ที่ทำงานจริงในแล็บปิดของเรา

### 8.5 RPKI/ROA — เปิดประตูแล้ว hijack หาย

เปิด ROV: เราใส่ ROA ลงใน r2 ว่า "10.19.10.0/24 ต้องมาจาก AS65001 เท่านั้น" แล้วให้ r2/r3 ตรวจ origin ก่อนรับ:

```text
roa4 table rpki_roas;
protocol static {
  roa4 { table rpki_roas; };
  route 10.19.10.0/24 max 24 as 65001;
  route 10.19.30.0/24 max 24 as 65003;
}
# ... ในแต่ละ protocol bgp (import filter เหมือนกันทุกตัว):
  ipv4 { import filter { if roa_check(rpki_roas, net, bgp_path.last) = ROA_INVALID then reject; accept; }; export all; };
  ipv4 { import filter { if roa_check(rpki_roas, net, bgp_path.last) = ROA_INVALID then reject; accept; }; export all; };
  ipv4 { import filter { if roa_check(rpki_roas, net, bgp_path.last) = ROA_INVALID then reject; accept; }; export all; };
  ipv4 { import filter { if roa_check(rpki_roas, net, bgp_path.last) = ROA_INVALID then reject; accept; }; export all; };
```

(ย่อเฉพาะส่วนที่เพิ่ม: `roa4 table` เก็บ ROA และ `roa_check(...) = ROA_INVALID` แล้ว reject — ฟังก์ชัน `roa_check` เทียบ prefix + origin AS กับตาราง ROA แล้วคืน VALID/INVALID/UNKNOWN)

ตาราง ROA ที่ r2 ใช้ตัดสิน:

```text
--- r2: show route table rpki_roas (ตาราง ROA ที่ใช้ตัดสิน valid/invalid)
BIRD 2.17.6 ready.
Table rpki_roas:
10.19.30.0/24-24 AS65003  [static1] * (200)
10.19.10.0/24-24 AS65001  [static1] * (200)
```

หลังเปิด ROV แล้วดูตาราง route ของ r2 และ r3:

```text
--- r2: show route (หลัง ROV — /25 หาย, /24 ยังอยู่)
10.19.10.0/24        unicast [to_r1_l12b] * (100) [AS65001i]
10.19.30.0/24        unicast [to_r3_l23] * (100) [AS65003i]
```

```text
--- r3: show route (หลัง ROV — /25 หาย, /24 ยังอยู่)
10.19.10.0/24        unicast [to_r1_l13] * (100) [AS65001i]
10.19.30.0/24        unicast [direct1] * (240)
```

`10.19.10.0/25` หายไปจากทั้งคู่ — เพราะมันเป็น **INVALID** (ROA บอกว่า /24 เป็นของ AS65001 และไม่อนุญาต /25 ที่แคบกว่า) จึงถูก drop ที่ import ส่วน `10.19.10.0/24` ที่มาจาก AS65001 ยังอยู่เพราะเป็น **VALID** นี่คือ RPKI/ROV ที่ทำงานจริงในแล็บ

### 8.6 Go ต่อ TCP 179 จริง แล้วถอด UPDATE ที่ bird ส่งมา

หลักฐานที่ดีที่สุดว่าเราเข้าใจ BGP จริง ๆ คือ**ไม่ใช้ birdc** แต่เปิด TCP socket ไปหา port 179 ด้วยมือ ทำ handshake เอง แล้วถอด UPDATE ที่ bird ส่งกลับมาเป็นตาราง:

```text
--- BGP session กับ bird (TCP 179) ที่ 10.19.24.2:179
peer_open: version=4 as=65002 hold=240s id=10.19.0.2 caps=1
keepalives=1 updates=3
prefix            origin  as_path           next_hop      local_pref
10.19.10.0/24     IGP    65001             10.19.14.1    100
10.19.30.0/24     IGP    65003             10.19.23.2    100
prefixes_decoded=2
```

อ่านทีละบรรทัด: โปรแกรม Go (รันใน namespace `g`, AS65002) ต่อ TCP ไปหา r2 แล้วได้ `peer_open` (version 4, AS 65002, hold 240 วินาที) แลก KEEPALIVE แล้วถอด UPDATE ได้ 2 prefix — `10.19.10.0/24` กับ `10.19.30.0/24` — พร้อม `origin=IGP`, `as_path`, `next_hop`, `local_pref` ครบ

ที่เห็น `updates=3` แต่ได้แค่ `prefixes_decoded=2` ไม่ใช่การนับพลาด: bird ปิดท้ายการส่ง route ชุดแรกด้วย **UPDATE ที่ไม่มีทั้ง withdrawn route และ NLRI** เรียกว่า **End-of-RIB marker** (RFC 4724 §2) แปลว่า "ส่งครบแล้ว" — ตัว parser ของเรานับมันเป็น UPDATE หนึ่งใบตามที่มันเป็นจริง แต่ไม่มี prefix ให้เพิ่มเข้าไป

สังเกตสองจุดที่ยืนยันกฎ iBGP จาก §3: **NEXT_HOP = `10.19.14.1`** (address ของ r1 ไม่ใช่ r2 — เพราะ iBGP ไม่แก้ NEXT_HOP) และ **LOCAL_PREF = 100** ปรากฏอยู่ (เพราะ iBGP ส่ง LOCAL_PREF — eBGP จะไม่ส่ง field นี้เลย)

---

## 9. เขียน BGP codec ใน Go

ทั้งหมดที่เห็นใน §8.6 มาจากโปรแกรมเดียว (`main.go`) ที่มีสองส่วน: **codec** (encode/parse message) และ **handshake** (ต่อจริง) เริ่มจาก header 19 ไบต์ที่เห็นใน §4 แล้ว

ส่วน encode/decode OPEN — ใจความเดียวที่ต้องรู้คือ 4-byte ASN: `encodeOpen` รับ AS ที่อาจเกิน 16 บิต ถ้าเกิน มันใส่ **AS_TRANS (`23456`)** ลงในช่อง 2 ไบต์ของ OPEN แล้วเอาค่าจริงไปไว้ใน capability แบบ 4 ไบต์ (RFC 6793) และ `parseOpen` อ่านกลับโดยดู capability ก่อน — เทสต์ `TestOpenOptionalParamKnownVector` ใน `main_test.go` ปักหมุดไบต์นี้ไว้ (OPEN ที่มี AS 4200000000 ต้องได้ AS_TRANS 23456 ในช่อง 2 ไบต์ + capability 65)

ส่วน AS_PATH แบบ 4 ไบต์ (RFC 6793) — ใจความคือ path ที่มี AS เกิน 65535 จะถูกแยกเป็น AS_PATH (2 ไบต์, AS ที่เกินใส่ 23456) + AS4_PATH (ของจริง):

```go
func splitASPath4(asns []uint32) (asPath2, asPath4 []uint32, err error) {
	const asTrans = 23456
	for _, a := range asns {
		if a > 0xffff {
			asPath2 = append(asPath2, asTrans)
		} else {
			asPath2 = append(asPath2, a)
		}
		asPath4 = append(asPath4, a)
	}
	return asPath2, asPath4, nil
}
```

(`mergeASPath4` ทำทางกลับกัน: เดิน AS_PATH กับ AS4_PATH คู่กันไป แล้วแทนที่ AS_TRANS ด้วยค่าจริงตำแหน่งเดียวกัน — เทสต์ `TestASPathFourByteSplit` ปักหมุดไบต์ทั้งขา split และขา merge)

ผลรัน codec ด้านล่างเป็น **ชุดค่าทดสอบ (deterministic)** ที่เลือกขึ้นมาเพื่อโชว์ encode/decode ไป-กลับ — ไม่ใช่ข้อความที่จับจาก session จริง (ของจริงอยู่ใน §8.6 และ AS ต่างกัน) — ทั้ง OPEN/KEEPALIVE/UPDATE และการ split:

```text
--- OPEN (65010 -> 65002, hold 90s)
hex: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff 00 1d 01 04 fd f2 00 5a 0a 13 18 01 00
parsed: version=4 my_as=65010 hold=90s id=10.19.24.1 optlen=0 caps=0

--- KEEPALIVE
hex: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff 00 13 04
parsed: type=KEEPALIVE len=19 (header เดียว ไม่มี body)

--- UPDATE (announce 10.19.10.0/24)
hex: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff 00 3d 02 00 00 00 22 40 01 01 00 40 02 06 02 02 fd ea fd e9 40 03 04 0a 13 0c 02 40 05 04 00 00 00 64 80 04 04 00 00 00 c8 18 0a 13 0a
parsed: origin=IGP as_path=[65002 65001] next_hop=10.19.12.2 local_pref=100 med=200 nlri=[10.19.10.0/24]

header_size=19
open_body_size=10
update_body_size=42
```

```text
--- AS_PATH 4-byte (RFC 6793): 65000 70000 80000
as_path (2-byte):  [65000 23456 23456]
as4_path (4-byte): [65000 70000 80000]
as_path hex:  02 03 fd e8 5b a0 5b a0
as4_path hex: 02 03 00 00 fd e8 00 01 11 70 00 01 38 80
merge กลับมา:  [65000 70000 80000]
as_trans=23456
asn_70000_bytes=4 asn_80000_bytes=4 asn_65000_bytes=2
```

และส่วน handshake — ตัวอ่าน message จากสาย (header 19 ไบต์ก่อน แล้วค่อย body) กับตัวถอด UPDATE:

```go
func readMsg(r io.Reader) (header, []byte, error) {
	hbuf := make([]byte, headerLen)
	if _, err := io.ReadFull(r, hbuf); err != nil {
		return header{}, nil, err
	}
	h, err := parseHeader(hbuf)
	if err != nil {
		return header{}, nil, err
	}
	bodyLen := int(h.length) - headerLen
	if bodyLen < 0 {
		return header{}, nil, fmt.Errorf("length %d น้อยกว่า header", h.length)
	}
	body := make([]byte, bodyLen)
	if _, err := io.ReadFull(r, body); err != nil {
		return header{}, nil, err
	}
	return h, body, nil
}
```

```go
func parseUpdate(body []byte) (update, error) {
	if len(body) < 4 {
		return update{}, errors.New("UPDATE สั้นเกิน 4 ไบต์")
	}
	wLen := int(binary.BigEndian.Uint16(body[0:2]))
	if 2+wLen > len(body) {
		return update{}, errors.New("withdrawn routes ตัด")
	}
	u := update{}
	withdrawn, err := parseNLRI(body[2 : 2+wLen])
	if err != nil {
		return update{}, fmt.Errorf("withdrawn: %w", err)
	}
	u.withdrawn = withdrawn
	pos := 2 + wLen
	if pos+2 > len(body) {
		return update{}, errors.New("attribute length ตัด")
	}
	attrLen := int(binary.BigEndian.Uint16(body[pos : pos+2]))
	pos += 2
	if pos+attrLen > len(body) {
		return update{}, errors.New("path attributes ตัด")
	}
	u.attrs, err = parseAttrs(body[pos : pos+attrLen])
	if err != nil {
		return update{}, err
	}
	pos += attrLen
	if pos < len(body) {
		u.nlri, err = parseNLRI(body[pos:])
		if err != nil {
			return update{}, fmt.Errorf("NLRI: %w", err)
		}
	}
	return u, nil
}
```

`parseUpdate` ไล่โครงสร้าง UPDATE ตาม RFC 4271 §4.3 เป๊ะ: withdrawn routes length → withdrawn routes → path attributes length → path attributes → NLRI (`NLRI` = Network Layer Reachability Information — ตัว prefix ที่ประกาศหรือถอนนั่นเอง) แล้ว `parseAttrs` ก็ถอด TLV แต่ละตัวออกมาเป็น `ORIGIN`/`AS_PATH`/`NEXT_HOP`/`LOCAL_PREF` ฯลฯ

ผลรวมทั้งหมดอยู่ใน `out/50_derived.txt` — ตัวเลขที่บทนี้ยกมาอ้างทุกตัวมีประตูตรวจใน `run_all.sh` ยืนยันว่าตรงกับที่วัดได้จริง:

```text
as_count=4
baseline_direct_aspath=65001
baseline_via_r2_aspath=65002 65001
prepend_aspath=65001 65001 65001
localpref=200
med_baseline=50
med_flip=50
med_baseline_nh=10.19.14.1
med_flip_nh=10.19.12.1
hijack_prefix=10.19.10.0/25
hijack_origin_as=65099
roa_valid_kept=1
roa_invalid_dropped=1
handshake_prefixes=2
header_size=19
open_body_size=10
as_trans=23456
namespaces_left=0
```

---

## 10. โจทย์

### 10.1 Drill — หกข้อที่ตอบได้จากผลรันในบทนี้

1. `out/10_r3_paths_baseline.txt` r3 เห็น 10.19.10.0/24 สองทาง — อ่านค่า `BGP.as_path` สองบรรทัด แล้วบอกว่า r3 เลือกทางไหน และเพราะกฎข้อไหนของ decision process (§5)
2. `out/20_r3_prepend.txt` ทาง direct มี AS_PATH `65001 65001 65001` — AS ตัว `65001` ซ้ำสามครั้งเกิดจากอะไร (ตอบโดยอ้างกลไก prepend ใน §8.2 ไม่ใช่เดา)
3. `out/21_r3_localpref.txt` r3 เลือกทางผ่าน r2 ทั้งที่ AS_PATH ยาวกว่า — อธิบายว่า LOCAL_PREF กับ AS_PATH ถูกตัดสินตามลำดับยังไง
4. `out/11_r2_med_baseline.txt` กับ `out/50_derived.txt` — best path ย้ายจาก `10.19.14.1` (baseline) ไป `10.19.12.1` (หลังสลับ MED) เพราะอะไร (อ้างค่า MED ที่เปลี่ยน)
5. `out/30_r2_hijack.txt` r2 รับ 10.19.10.0/25 จาก AS65099 — ทำไม r2 ถึงเชื่อ ทั้งที่ prefix นี้ไม่ใช่ของ AS65099 และ `out/34_r2_roa.txt` บอกว่า ROA ระบุเจ้าของเป็นใคร
6. `out/13_handshake.txt` NEXT_HOP เป็น `10.19.14.1` ไม่ใช่ address ของ r2 — อธิบายว่าทำไม (อ้างกฎ iBGP จาก §3)

### 10.2 Mini-project — `bgpmini`: บอกได้ว่า route ไหนจะชนะ

เป้าหมาย: เครื่องมือที่รับ "เส้นทางหลายเส้นไป prefix เดียว" แล้วตอบว่า BGP จะเลือกเส้นไหน — และพิสูจน์คำตอบด้วยผลรันจากบทนี้

ข้อกำหนดขั้นต่ำ:

1. รับ route หลายเส้นในรูป `as_path,local_pref,med,origin,next_hop` (อ่านจากไฟล์หรือ flag) — ห้าม hardcode ผลลัพธ์
2. ใช้ decision process §5 ไล่ตามลำดับ (อย่างน้อย LOCAL_PREF → AS_PATH length → ORIGIN → MED) แล้วพิมพ์ route ที่ชนะพร้อมเหตุผลว่าชนะที่กฎข้อไหน
3. ตรวจ input ทุกบรรทัด (AS_PATH ต้องเป็นเลขคั่นช่องว่าง, LOCAL_PREF/MED ต้องเป็นเลข) และบอกเลขบรรทัดที่ผิด
4. มีโหมด `-prepend <n>` ที่จำลอง prepend: เติม AS แรกซ้ำ n ครั้งลงใน AS_PATH แล้วคำนวณใหม่
5. เขียนเทสต์อย่างน้อยสามตัว: LOCAL_PREF สูงกว่าชนะทั้งที่ AS_PATH ยาวกว่า (ตรงกับ out/21), AS_PATH สั้นกว่าชนะเมื่อ LOCAL_PREF เท่ากัน (ตรงกับ out/10), และ prepend เปลี่ยนผู้ชนะ (ตรงกับ out/20)

เกณฑ์ผ่าน: ป้อนสามกรณีจากบทนี้เข้าไปแล้วได้ผู้ชนะตรงกับเครื่องหมาย `*` ใน `out/10_r3_paths_baseline.txt`, `out/20_r3_prepend.txt`, `out/21_r3_localpref.txt` ทั้งสามกรณี — ถ้าไม่ตรง แปลว่า decision process ในโค้ดยังไม่ถูก

---

## สรุป

- **internet ไม่ใช่บ้านหลังเดียว** — มันคือ ~80,000 AS ที่ต่างเจ้าของ ต่าง policy ไม่มีใครไว้ใจใคร — OSPF (แผนที่ทั้งใบ) ขยายไม่ไหว จึงต้องมี BGP (path vector)
- **path vector = ประกาศเส้นทางทั้งเส้น (AS_PATH)** แทนการถือ topology — สเกลได้เพราะไม่ต้องรู้ทั้งโลก และ loop prevention ได้ฟรีจากการเห็นเลข AS ตัวเองใน path
- **BGP วิ่งบน TCP 179** ด้วย FSM (Idle ไล่ไปจนถึง Established) และ message 4 ชนิด (OPEN/KEEPALIVE/UPDATE/NOTIFICATION) ทุกตัวมี header 19 ไบต์
- **eBGP กับ iBGP ต่างกันที่ NEXT_HOP, LOCAL_PREF, TTL และ full mesh** — สองข้อแรกเห็นชัดใน handshake จริง (§8.6)
- **BGP เลือกทางด้วย policy ไม่ใช่ shortest path** — LOCAL_PREF → AS_PATH → MED คือสามปุ่มที่ปรับได้ (prepend/LOCAL_PREF/MED ทดลองจริงครบทั้งสาม)
- **BGP เชื่อเพื่อนบ้านโดยปริยาย** จึงเกิด hijack ได้จริง (Pakistan 2008, Verizon 2019, Facebook 2021) — RPKI/ROV + prefix filter + RFC 8212 (default reject) คือคำตอบ และ adoption ยังไม่ 100%
- **หลักฐานว่าเข้าใจจริง = เขียน codec เองแล้วต่อ TCP 179 ไปหา bird** ถอด UPDATE กลับมาได้ทีละ attribute — ไม่ใช่แค่อ่าน `birdc show route`

จากตรงนี้ ตอนหน้าจะกลับเข้าไปข้างในบ้านอีกครั้ง: เราเรียนว่า routing ทำงานที่ layer 3 แล้ว ที่จริงยังมี "สวิตช์" ที่ทำงานที่ layer 2 — มันเรียน MAC address ยังไง, broadcast domain คืออะไร และ VLAN แยกเครือข่ายเดียวกันออกเป็นหลายส่วนได้ยังไง

← ตอนก่อน: [OSPF: router คุยกันเองด้วยแผนที่เดียวกัน — link-state, Dijkstra และวันที่ลิงก์ขาด](/blog/post.html?slug=2026-12-01-network-18-ospf-interior-routing)

---

## เชิงอรรถ

[^1]: **customer / provider / peer / transit** — customer จ่ายเงินให้ provider เพื่อได้เส้นทางไป internet ส่วนที่เหลือ · peer สองรายแลก traffic กันฟรี (ไม่มีใครจ่ายใคร) · transit คือ AS ที่รับจ้างส่งต่อ traffic ของคนอื่น ทั้งสามคำนี้เป็น "ธุรกิจ" ของ internet ไม่ใช่แค่ศัพท์เทคนิค และ BGP policy เกือบทั้งหมดถูกกำหนดโดยความสัมพันธ์เหล่านี้

[^2]: **iBGP full mesh** — เพราะ iBGP ไม่ส่งต่อ route ที่เรียนมาจาก iBGP ให้ iBGP ตัวอื่น (กัน loop) ทุกคู่ iBGP จึงต้องต่อกันครบ (full mesh) — พอ router เยอะ full mesh ระเบิด (N x N session) ทางแก้คือ **route reflector** (ตัวกลางที่ยอมสะท้อน route ให้) ซึ่งเป็นเรื่องของ network design ขั้นสูง ตอนนี้รู้แค่ว่า "iBGP มีกฎไม่ให้ส่งต่อ" ก็พอ

[^3]: **network namespace** — การแยก network stack (interface, routing table, firewall, port) ออกจากกันใน kernel เดียวกัน ใช้ `ip netns add` สร้าง และ `ip netns exec <ชื่อ> <คำสั่ง>` เพื่อรันคำสั่งข้างใน — กลไกเดียวกับ container · ในบทนี้ใช้สร้าง "router ห้าตัว" บนเครื่องเดียวโดยไม่กระทบ network ของเครื่องจริง

[^4]: **path vector vs distance vector vs link state** — distance-vector (RIP) บอกแค่ระยะทาง ไม่รู้เส้นทางจริง → count-to-infinity · link-state (OSPF) ถือแผนที่ทั้งใบ → ขยายไม่ไหว · path vector (BGP) ประกาศเส้นทางทั้งเส้น → จับ loop ได้ (เห็นเลขตัวเองใน AS_PATH) และสเกลได้ (ไม่ต้องรู้ topology ทั้งหมด) — นี่คือวิวัฒนาการของ routing protocol สามรุ่น

[^5]: **decision process ไม่ได้บังคับใน RFC** — RFC 4271 §9.1 บอกว่าการเลือก route ต้องเป็น "deterministic" (ผลแน่นอน) แต่ลำดับที่ไล่จริง ๆ (LOCAL_PREF → AS_PATH → ...) เป็นของ vendor — Cisco ใช้ลำดับนี้ และ vendor ส่วนใหญ่ทำตาม · จุดที่สำคัญคือ RFC เปิดให้ implement ต่างกันได้ จึงมีกรณี route ที่ "ชนะ" ต่างกันระหว่างยี่ห้อ router ในบาง corner case

[^6]: **valley-free / Gao–Rexford** — แบบจำลองว่า internet ที่ "มีเหตุผลทางธุรกิจ" จะไม่มี traffic ไหล "ขึ้นแล้วลง" ผ่านจุดที่ไม่ควร (customer → provider → peer → ...) เพราะแปลว่ามีคนยอมส่ง traffic ให้คนอื่นโดยไม่ได้เงิน · งานของ Lixin Gao และ Jennifer Rexford (1999–2001) ตั้งเป็นสมมติฐานที่ใช้ตรวจ route leak ในปัจจุบัน

[^7]: **Facebook outage 2021** — รายละเอียดเชิงกลไก: คำสั่ง maintenance ตัด backbone ทั้งหมดของ Facebook จากเครือข่าย แล้ว DNS server ซึ่งถูกออกแบบให้ "ถอน BGP route ถ้าติดต่อ data center ไม่ได้" ก็ถอน route ของตัวเองออกจาก internet ทั้งหมด — ผลคือไม่มีใคร resolve facebook.com ได้ จนกว่าทีมวิศวกรจะเข้า data center จริงเพื่อ reset อุปกรณ์ (อ้างอิงจากโพสต์ของ Facebook engineering และรายงานของ Cloudflare)

[^8]: **bird2** — implementation ของ BGP (และ OSPF/RIP) แบบ open source ที่ใช้กันกว้างขวางบน Linux (มีใน Debian) — ใช้ `birdc` เป็น CLI คุยกับ daemon · ในบทนี้ใช้ bird2 เป็นทั้ง "router จริง" ของแล็บ และเป็นปลายทางที่โปรแกรม Go ต่อเข้าไปทำ handshake
