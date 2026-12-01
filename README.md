# Network Portfolio

> **นางสาวภัทราพร ศรีชนะ**  รหัสนักศึกษา 673380419-7

---

## สารบัญ

- [เกี่ยวกับ Portfolio นี้](#เกี่ยวกับ-portfolio-นี้)
- [Certificate](#certificate)
- [Labs](#labs)
  - [Lab 1 — Basic Network & Protocol Analysis](#lab-1--basic-network--protocol-analysis)
  - [Lab 2 — Secure & Scalable VLAN Design](#lab-2--secure--scalable-vlan-design-router-on-a-stick)
  - [Lab 3 — MIME File Transfer over Router-on-a-Stick](#lab-3--mime-file-transfer-over-router-on-a-stick)
  - [Lab 4 — Simulated Internet with Stateful vs Stateless](#lab-4--simulated-internet-with-stateful-vs-stateless)
  - [Lab 5 — Internet Edge + ISP Serial WAN + Microservices](#lab-5--internet-edge--isp-serial-wan--microservices)
- [Assignments](#assignments)
  - [Assignment 1 — Essay: เครือข่ายในชีวิตประจำวัน](#assignment-1--essay-เครือข่ายในชีวิตประจำวัน)
  - [Assignment 2 — Topology: ประเภทของเครือข่าย](#assignment-2-topology-ประเภทของเครือข่าย)
  - [Assignment 3 — Not Simple Network (Packet Tracer)](#assignment-3--not-simple-network-packet-tracer)
  - [Assignment 4 — TCP/UDP Protocol Analysis](#assignment-4--tcpudp-protocol-analysis)

---

##  เกี่ยวกับ Portfolio นี้

Portfolio นี้รวบรวมงานจากรายวิชาเครือข่ายคอมพิวเตอร์ ซึ่งประกอบด้วย Lab จากการทดลองใน Cisco Packet Tracer และ Assignment ที่เกี่ยวข้องกับการวิเคราะห์โปรโตคอลในระดับต่างๆ ของ OSI Model ตั้งแต่ชั้น Physical ไปจนถึง Application Layer

---
##  Certificate 
<img width="1240" height="841" alt="Network_certificate" src="https://github.com/user-attachments/assets/214f846f-125b-41b4-9b5e-a2731087668f" />


- Cisco Packet Tracer Certified ผ่านการทดสอบและได้รับใบประกาศนียบัตรหลักสูตรพื้นฐานจาก Cisco Networking Academy โดยคณะวิทยาศาสตร์ มหาวิทยาลัยขอนแก่น

---

##  Labs

### Lab 1  Basic Network & Protocol Analysis

Link : [https://drive.google.com/drive/folders/1IZAFte5lCYznwRec4ghbgVuIpPEPmuom?usp=drive_link](https://drive.google.com/drive/folders/1IZAFte5lCYznwRec4ghbgVuIpPEPmuom?usp=drive_link)

> **เป้าหมาย:** สร้างเครือข่ายพื้นฐานและวิเคราะห์กระบวนการทำงานของโปรโตคอล ARP และ ICMP รวมถึงฝึกแก้ไขปัญหาเครือข่ายเบื้องต้น

**อุปกรณ์ที่ใช้:**
- Router 2911 (R1), Switch 2960 (S1), PC 2 เครื่อง (PC1: `192.168.1.10`, PC2: `192.168.1.11`)

**สิ่งที่ทำใน Lab:**
- กำหนดค่า IP Address แบบ Static บน PC และ Router
- ทดสอบการเชื่อมต่อด้วย `ping` และตรวจสอบ ARP Table ด้วย `arp -a`
- ตรวจสอบ MAC Address Table บน Switch ด้วย `show mac address-table`
- วิเคราะห์แพ็กเก็ต ARP และ ICMP ใน Simulation Mode (Worksheet 2)
- จำลองและแก้ไขปัญหาเครือข่าย: Wrong Subnet Mask, Interface Shutdown และ Incorrect Gateway (Worksheet 3)

**ผลการตรวจสอบ (Worksheet 1):**

| Checkpoint | คำสั่ง | ผล |
| :--- | :--- | :--- |
| R1 Interface Status | `show ip int brief` | G0/0 UP/UP (PASS) |
| S1 VLAN Config | `show vlan brief` | VLAN 1 Active (PASS) |
| PC1 Connectivity | `ping 192.168.1.11` | Success (4 replies) (PASS) |
| ARP Resolution | `arp -a` on PC1 | 2+ entries (PASS) |
| MAC Learning | `show mac address-table` | 2 dynamic entries (PASS) |

**ผลการวิเคราะห์โปรโตคอล (Worksheet 2):**
- **ARP Request Frame:** Source MAC `0050.7966.6803` → Destination MAC `FFFF.FFFF.FFFF` (Broadcast), ARP Opcode `1`
- **ICMP Echo Packet:** TTL `128`, Protocol Field `1`
- **Encapsulation Chain:** `Data → ICMP Header → IP Header → Ethernet Header → Bits`

**สิ่งที่ได้เรียนรู้:**
- ARP ทำงานก่อน ICMP/TCP เสมอ เพื่อแปลง IP เป็น MAC Address ก่อนส่ง Ethernet Frame
- Switch ทำงานที่ Layer 2 จึงไม่ต้องการ IP Address ในการ Forward Frame
- TTL ในส่วนหัว IP ช่วยป้องกันไม่ให้ Packet วนซ้ำไม่สิ้นสุดในเครือข่าย
- 
---

### Lab 2  Secure & Scalable VLAN Design (Router-on-a-Stick)

Link : [https://drive.google.com/drive/folders/1Wxnx-LAd4KSKwy5-uOdzWnxKEmjExQwB?usp=drive_link](https://drive.google.com/drive/folders/1Wxnx-LAd4KSKwy5-uOdzWnxKEmjExQwB?usp=sharing)

> **เป้าหมาย:** ออกแบบและตั้งค่า VLAN พร้อม Subnetting (`/26`) เพื่อแยก Traffic อย่างปลอดภัย และทำ Inter-VLAN Routing แบบ Router-on-a-Stick

**Address Table (Major Network: `192.168.10.0/24` | Mask `/26`: `255.255.255.192`):**

| VLAN | ชื่อ | Subnet | อุปกรณ์และ IP |
| :--- | :--- | :--- | :--- |
| 10 | USERS | `192.168.10.0/26` | R1 `G0/0.10` (`.1`), PC-A (`.10`) |
| 20 | SERVERS | `192.168.10.64/26` | R1 `G0/0.20` (`.65`), PC-B (`.70`) |
| 99 | MANAGEMENT | `192.168.10.128/26` | R1 `G0/0.99` (`.129`), PC-C (`.130`), S1 SVI (`.131`) |
| 999 | BLACKHOLE | — | พอร์ตที่ไม่ได้ใช้งาน (`shutdown`) |

**ผลการตรวจสอบ (Worksheet 1):**

| Checkpoint | คำสั่ง | ผล |
| :--- | :--- | :--- |
| VLANs exist | `show vlan brief` | VLAN 10, 20, 99, 999 Active (Pass) |
| Trunk active | `show int trunk` | `Gig0/1` โหมด 802.1Q อนุญาต VLAN 10, 20, 99 (Pass) |
| Router subifs | `show ip int br` | สถานะ up/up (Pass) |
| Inter-VLAN ping | `ping` | PC-A, PC-B, PC-C และ S1 Management Ping ผ่าน (0% loss) (Pass) |

**การ Troubleshoot ที่ทำ (Part 5):**
- **Scenario A (Wrong VLAN Assignment):** ย้าย PC-B ไป VLAN ผิด (VLAN 10 / 999) ทำให้ Ping ไม่ผ่าน → แก้โดยย้ายกลับ VLAN 20
- **Scenario B (Missing VLAN on Trunk):** ลบ VLAN 99 ออกจาก Trunk ทำให้ Ping ไป S1 (`192.168.10.131`) ไม่ได้ → แก้โดยเพิ่ม VLAN 99 กลับเข้า Allowed List
- **Scenario C (Wrong Gateway):** เปลี่ยน Default Gateway ของ PC-A เป็น IP ที่ผิด ทำให้สื่อสารข้าม VLAN ไม่ได้ → แก้กลับเป็น `192.168.10.1`

**สิ่งที่ได้เรียนรู้:**
- ใช้หลักการ 1 VLAN = 1 Subnet เพื่อแยก Broadcast Domain และควบคุมการเข้าถึงผ่าน Router
- แยก Management Traffic ไปไว้ที่ VLAN 99 (หลีกเลี่ยง VLAN 1) และย้ายพอร์ตที่ไม่ใช้งานไป VLAN 999 พร้อม `shutdown` เพื่อความปลอดภัย
- Router-on-a-Stick ใช้ 802.1Q Tagging ทำให้พอร์ตเดียวของ Router จัดการได้หลาย VLAN

---

### Lab 3  MIME File Transfer over Router-on-a-Stick

Link : [https://drive.google.com/drive/folders/1bze9bJsukcZExQlEPsAbdVDcoXuD6qkc?usp=drive_link](https://drive.google.com/drive/folders/1bze9bJsukcZExQlEPsAbdVDcoXuD6qkc?usp=sharing)

> **เป้าหมาย:** ตั้งค่า Inter-VLAN Routing และวิเคราะห์กระบวนการส่งไฟล์แบบ MIME (JSON Header + Binary Payload) ข้าม VLAN ในแต่ละ Layer ของ OSI Model

**Topology:**
```text
PC1-Client (VLAN 10: 192.168.10.10/24)
        \
         [S1] --- trunk (802.1Q) --- [R1] (G0/0.10: .10.1, G0/0.20: .20.1)
        /
PC2-Server (VLAN 20: 192.168.20.20/24)
```

> **หมายเหตุ (Part 3–4):** เนื่องจาก Cisco Packet Tracer ไม่รองรับการรันสคริปต์ Python MIME Server จึงใช้ **Simulation Mode** แทน Wireshark ในการจำลองและวิเคราะห์แพ็กเก็ต

**การวิเคราะห์ Packet (Simulation Mode):**

| Layer | Field | สิ่งที่สังเกต |
| :--- | :--- | :--- |
| Ethernet | Src/Dst MAC | ทิศทางการส่ง Frame |
| 802.1Q | VLAN ID | การแบ่ง Segment ข้าม Trunk |
| IP | TTL | พฤติกรรมการ Routing |
| TCP | Flags | ความน่าเชื่อถือ (3-Way Handshake: SYN, SYN-ACK, ACK) |
| Payload | JSON | ข้อมูล MIME Metadata |

**การ Troubleshoot ที่ทำ (Part 5):**

| สถานการณ์ | อาการ | การแก้ไข |
| :--- | :--- | :--- |
| Broken Routing (`shutdown` Subinterface `g0/0.20`) | Ping ไม่ผ่าน (100% loss) | `no shutdown` บน Subinterface `g0/0.20` |
| Firewall Block (ACL 100 บล็อกพอร์ต 65432) | Telnet พอร์ต 65432 ขึ้น `Connection refused` | ตรวจสอบ/ลบ ACL ที่บล็อกพอร์ตบน Router |
| Wrong Gateway | ARP Incomplete / Ping 100% loss | แก้ Default Gateway บน PC ให้ถูกต้อง |
| Packet Loss Simulation (`shutdown` พอร์ต `g0/0`) | Ping ขาดช่วง / เกิด TCP Retransmission | `no shutdown` บนพอร์ต `g0/0` |

**สิ่งที่ได้เรียนรู้:**
- ข้อมูลระดับ Application (JSON/MIME) ยังคงครบถ้วนหลังผ่านกระบวนการ Encapsulation และ Decapsulation หลายชั้น
- Routing Decision เกิดที่ Layer 3 บน Router โดยอ้างอิง IP และ Routing Table
- ARP ต้องทำงานก่อน TCP เสมอ เพื่อหา MAC Address ในระดับ Layer 2

---

### Lab 4  Simulated Internet with Stateful vs Stateless

Link : [https://docs.google.com/document/d/1g3yDFS_eIdvj7IYw1kJsOH6J4m5yxQn1IEmbosHGN6U/edit?tab=t.0](https://docs.google.com/document/d/1g3yDFS_eIdvj7IYw1kJsOH6J4m5yxQn1IEmbosHGN6U/edit?tab=t.0)

> **เป้าหมาย:** จำลองระบบ Internet (`10.10.12.0/30`) เชื่อม 2 Private LAN ด้วย Static Route + NAT Overload บนอุปกรณ์จริง พร้อม Deploy และเปรียบเทียบ Stateless กับ Stateful API ผ่าน Podman

**Topology:**
```text
        10.10.12.0/30 "Public/Internet"
         ┌──────────────────────┐
   R1 (10.10.12.1)       R2 (10.10.12.2)
         │                      │
LAN A: 192.168.10.0/24   LAN B: 192.168.20.0/24
   ServerA (.10)              ServerB (.10)
   ClientA (.50)              ClientB (.50)
```

**การตั้งค่าหลัก (R1 — LAN A):**
```text
interface g0/0
 ip address 10.10.12.1 255.255.255.252
 ip nat outside
 no shutdown
interface g0/1
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
 no shutdown
ip route 192.168.20.0 255.255.255.0 10.10.12.2
access-list 10 permit 192.168.10.0 0.0.0.255
ip nat inside source list 10 interface g0/0 overload
```

**ผลการ Deploy และทดสอบ (Part 2–3):**
- **IaC & Containers:** รัน `mockup-infra` และ Build/Deploy Container ด้วย Podman สำเร็จ (`stateless-api` พอร์ต `3000`, `stateful-api` พอร์ต `3001`) ทดสอบ Layer 7 Endpoints ด้วย `python manage.py test` ผ่าน **5/5**
- **การเชื่อมต่อ LAN:** ClientA (`192.168.10.50`) Ping ไป ServerA (`192.168.10.10`) ผ่าน 4/4 (0% loss) *(หมายเหตุ: ตอนทดสอบยิง `curl` ผ่าน PowerShell พบ `Unable to connect to the remote server` จึงตรวจสอบผล API ผ่าน Web Browser `/info` บนเครื่องโฮสต์)*

**เปรียบเทียบ Stateless vs Stateful API:**

| คุณสมบัติ | Stateless API (Port 3000) | Stateful API (Port 3001) |
| :--- | :--- | :--- |
| จำ Request เดิมได้? | ไม่จำ (แต่ละ Request เป็นอิสระ) | จำได้ผ่าน Session ID / Active Carts |
| เหมาะกับ | Public REST API | Shopping Cart, User Session |
| ผล Lab | ตอบกลับทันทีโดยไม่เก็บสถานะ | ต้องส่ง `Session-ID` ใน Header เพื่อรักษาสถานะ |

**สิ่งที่ได้เรียนรู้:**
- NAT ไม่กระทบต่อ Logical Session Identity ของแอปพลิเคชัน
- Static Route + NAT Overload ช่วยให้ Private LAN เข้าถึง Remote Service ข้าม Public Network ได้
- Stateful Service ต้องการ Session Header ในทุก Request ที่ข้ามเครือข่าย

---

### Lab 5  Internet Edge + ISP Serial WAN + Microservices

Link : https://drive.google.com/drive/folders/12E7ywFJELpVDCZlCXBBcJgEz8Pd3Q32d?usp=sharing

> **เป้าหมาย:** จำลองการ Deploy ระบบ Enterprise โดยใช้ Serial WAN เชื่อม 2 Site ผ่าน ISP Domain พร้อม NAT Overload และทดสอบการเชื่อมต่อข้ามเครือข่ายไปยัง ServerA/B และ Internet *(ดำเนินการต่อจนสมบูรณ์ใน Cisco Packet Tracer)*

**อุปกรณ์ที่ใช้:**
- Router 2911 x3 (R1 Edge Router, R2 Branch Router, Internet Router)
- Switch 2960 x2, Server-PT x2 (Server1 / ServerA, Server2 / ServerB)
- สาย Serial Link เชื่อม R1 และ R2 ผ่าน ISP Network

**Topology:**
```text
        INTERNET (8.8.8.8/24)
             │
         R1 G0/0 [NAT OUTSIDE] (8.8.8.1/24)
             │
         R1 S0/3/0 ── 100.10.10.0/30 ── R2 S0/3/0
             │                                │
         R1 G0/1 (LAN A)              R2 G0/1 (LAN B)
         192.168.10.1                 192.168.20.1
             │                                │
          Server1                          Server2
      (192.168.10.10)                  (192.168.20.10)
```

**Address Table:**

| Device | Interface | IP | Role |
| :--- | :--- | :--- | :--- |
| Internet | G0/0 | 8.8.8.8/24 | Simulated Internet |
| R1 | G0/0 | 8.8.8.1/24 | Internet (NAT Outside) |
| R1 | S0/3/0 | 100.10.10.1/30 | ISP Serial Link (DCE) |
| R1 | G0/1 | 192.168.10.1/24 | LAN A Gateway (NAT Inside) |
| R2 | S0/3/0 | 100.10.10.2/30 | ISP Serial Link |
| R2 | G0/1 | 192.168.20.1/24 | LAN B Gateway |
| Server1 (ServerA) | eth0 | 192.168.10.10/24 | LAN A Server |
| Server2 (ServerB) | eth0 | 192.168.20.10/24 | LAN B Server |

**การตั้งค่าหลัก R1 (Internet Edge Router):**
```text
interface g0/0
 ip address 8.8.8.1 255.255.255.0
 ip nat outside
 no shutdown
interface g0/1
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
 no shutdown
interface s0/3/0
 ip address 100.10.10.1 255.255.255.252
 clock rate 64000
 no shutdown
ip route 192.168.20.0 255.255.255.0 100.10.10.2
ip route 0.0.0.0 0.0.0.0 8.8.8.8
access-list 10 permit 192.168.10.0 0.0.0.255
ip nat inside source list 10 interface g0/0 overload
```

**การตั้งค่าหลัก R2 (Branch Router):**
```text
interface g0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface s0/3/0
 ip address 100.10.10.2 255.255.255.252
 no shutdown
ip route 192.168.10.0 255.255.255.0 100.10.10.1
ip route 0.0.0.0 0.0.0.0 100.10.10.1
```

> **หมายเหตุ (Part 2 Microservices):** เนื่องจาก Cisco Packet Tracer ไม่รองรับการรันสคริปต์ Python Microservices (พอร์ต 8000–8002, 9000) จึงใช้การทดสอบเรียกหน้าเว็บ HTTP (พอร์ต 80) ข้าม Serial WAN แทน

**ผลการทดสอบ (Part 3 WAN + Internet Testing):**

| การทดสอบ | ปลายทาง | ผล |
| :--- | :--- | :--- |
| ping Server2 จาก Server1 (LAN A → LAN B) | `192.168.20.10` | Pass (4/4, 0% loss) |
| เปิดหน้าเว็บ HTTP ข้าม Serial WAN จาก Server1 | `http://192.168.20.10` | Pass (โหลดหน้าเว็บได้) |
| ping Internet จาก Server1 | `8.8.8.8` | Pass (4/4, 0% loss) |
| ตรวจสอบ NAT Overload บน R1 | `show ip nat translations` | Pass (`192.168.10.10` → `8.8.8.1`) |
| ping R2 → R1 ผ่าน Serial Link | `100.10.10.1` | Pass (5/5, 100%) |

**Routing Table ที่ตรวจสอบได้:**
- **R1:** Static route → `192.168.20.0/24` via `100.10.10.2`, Default route → `0.0.0.0/0` via `8.8.8.8` (`G0/0`)
- **R2:** Static route → `192.168.10.0/24` via `100.10.10.1`, Default route → `0.0.0.0/0` via `100.10.10.1`

**สิ่งที่ได้เรียนรู้:**
- Serial Interface ต้องกำหนด `clock rate` ฝั่ง DCE เพื่อให้ Link ทำงาน
- NAT Overload (PAT) ช่วยให้เครื่องใน Private LAN ออก Internet ผ่าน Public IP ของ Edge Router ได้
- Default Route `0.0.0.0/0` บน R2 ชี้กลับ R1 เพื่อให้ Traffic ออก Internet ผ่าน Edge Router ได้
- Routing ข้าม WAN ต้องมี Static Route ทั้งสองทิศทาง มิฉะนั้น Reply Packet จะหาทางกลับไม่ได้

---

##  Assignments

### Assignment 1  Essay: เครือข่ายในชีวิตประจำวัน

Link : https://docs.google.com/document/d/15nR_fr3V4wYsaUErLR_w03lFrO78MWazx5NGvV8jDaQ/edit?tab=t.0

> **หัวข้อ:** เครือข่ายคอมพิวเตอร์ที่ฉันรู้จักในชีวิตประจำวัน

เขียน Essay อธิบายบทบาทและกระบวนการทำงานของเครือข่ายคอมพิวเตอร์ในชีวิตประจำวัน ตั้งแต่การสื่อสารผ่านแอปพลิเคชันแชต การส่งอีเมล ไปจนถึงการใช้แผนที่นำทาง โดยเชื่อมโยงกับแนวคิดด้าน **Flow, Standards, Faults และ Troubleshooting**

**ประเด็นหลักที่นำเสนอ:**
- **Flow (กระบวนการสื่อสาร):** การรับส่งข้อความและรูปภาพผ่าน Messenger, LINE และ Email โดยเชื่อมต่อผ่าน Wi-Fi หรือ 4G/5G ไปประมวลผลที่เซิร์ฟเวอร์แล้วส่งกลับมาในไม่กี่วินาที
- **Standards (มาตรฐานโปรโตคอล):** การส่ง-รับอีเมลด้วยมาตรฐาน **SMTP** (ส่งเมล) และ **IMAP** (รับเมล)
- **Real-time Navigation:** การทำงานร่วมกันระหว่าง **GPS** และเซิร์ฟเวอร์ของ Google Maps เพื่อแสดงเส้นทางและสภาพการจราจรแบบเรียลไทม์
- **Faults & Troubleshooting:** วิธีแก้ปัญหาเบื้องต้นเมื่อเมลส่งไม่ออก ไฟล์แนบใหญ่เกินไป หรือสัญญาณอินเทอร์เน็ตอ่อน (ตรวจสอบขนาดไฟล์, รีสตาร์ทอินเทอร์เน็ต, เปลี่ยนเครือข่ายหรือย้ายจุดรับสัญญาณ)
- 
---

### Assignment 2 Topology: ประเภทของเครือข่าย

Link : https://drive.google.com/file/d/1A1093iJh9UHp4YWvjt8kE15aRwyo9P71/view

> **เป้าหมาย:** ตอบคำถามและสร้าง Topology จำลองใน Cisco Packet Tracer แสดงเครือข่าย 3 ประเภท

| คำถาม | คำตอบและ Topology ที่สร้าง |
| :--- | :--- |
| **1. เครือข่ายที่เล็กที่สุดคืออะไร?** | **Peer-to-Peer (P2P)** เชื่อมต่อระหว่าง `PC0` และ `PC1` โดยตรงด้วยสายเคเบิล ไม่ต้องใช้อุปกรณ์เครือข่ายขั้นกลาง |
| **2. เครือข่ายที่ต้องใช้ Switch?** | **LAN (Local Area Network)** ใช้ `Switch0` (2960-24TT) เป็นศูนย์กลางเชื่อมต่ออุปกรณ์หลายเครื่อง (`PC2`, `PC3`, `PC4`) ให้อยู่ในเครือข่ายเดียวกัน |
| **3. เครือข่ายที่ต้องใช้ Router?** | **Internetwork** ใช้ `Router1` (ISR4321) เชื่อมต่อเครือข่าย LAN ที่แยกจากกัน 2 วง (`Switch0(1)` และ `Switch0(2)`) เข้าด้วยกัน |

---

### Assignment 3  Not Simple Network (Packet Tracer)

ไฟล์ Packet Tracer: https://drive.google.com/file/d/15yugUSlHxAITBOP5AJuDTp-jtdRf4hEI/view

**สิ่งที่ทำ:**
- ออกแบบและจำลองโครงสร้างเครือข่ายที่มีหลาย Subnet ใน Cisco Packet Tracer
- กำหนดค่า IP Address และ Routing ระหว่างเครือข่าย
- ทดสอบการเชื่อมต่อระหว่างอุปกรณ์ต่างเครือข่ายให้สื่อสารกันได้สำเร็จ

---

### Assignment 4  TCP/UDP Protocol Analysis

Link : https://docs.google.com/document/d/1OCix0QNmvGlZae61DLjHTsKiveSftoXHGIbm8DNAp84/edit?tab=t.0#heading=h.93qvykcp1etz

> **เป้าหมาย:** สร้าง Network Traffic หลายประเภทพร้อมกันไปยัง `MultiServer` (`192.168.1.254` / `multiserver.pt.ptu`) และวิเคราะห์การทำงานของ **Multiplexing, TCP และ UDP** ผ่าน Simulation Mode ใน Cisco Packet Tracer

#### Part 1: Network Traffic & Multiplexing
- เตรียม ARP Table ด้วยคำสั่ง `ping -n 1 192.168.1.255` (Broadcast)
- สร้าง Traffic พร้อมกันจาก HTTP Client, FTP Client, DNS Client และ E-Mail Client
- สังเกตการทำงานของ **Multiplexing** (PDU หลายโปรโตคอลวิ่งสลับกันบนสายเดียวกัน) โดยสีของซองจดหมายแยกตามโปรโตคอล เช่น เขียว = TCP, ม่วง = HTTP, ส้ม/น้ำตาล = DNS, ฟ้า/เทา = FTP

#### Part 2: การวิเคราะห์โปรโตคอล TCP และ UDP

| โปรโตคอล | Transport Layer | Port ปลายทาง | ผลการสังเกตจาก PDU Details |
| :--- | :--- | :--- | :--- |
| **HTTP** | TCP (Reliable) | `80` | ต้องรอ **TCP 3-Way Handshake** (SYN → SYN-ACK → ACK) ให้เสร็จก่อนจึงเริ่มส่ง HTTP Request ได้ พบการใช้ Flag `ACK, PSH` และการสลับ Source/Destination Port ทุกครั้งที่โต้ตอบ |
| **FTP** | TCP (Reliable) | `21` | เริ่มด้วย Flag `SYN` และมีการเพิ่มค่า Sequence/Acknowledgement Number ตามลำดับ เมื่อเชื่อมต่อสำเร็จ Server ตอบกลับ `Code: 220 (Welcome to PT Ftp server)` |
| **DNS** | UDP (Unreliable) | `53` | แบบ Connectionless **ไม่มี Handshake** และไม่มี Sequence/Ack Number ส่งคำถามไปแล้วได้รับ `DNS Answer` ระบุ IP `192.168.1.254` กลับมาทันที |
| **Email** | TCP (Reliable) | `25` (SMTP) / `110` (POP3) | ใช้ **SMTP (Port 25)** ส่งออกอีเมล และ **POP3 (Port 110)** รับอีเมล ทำงานบน TCP เพื่อรับประกันว่าข้อมูลอีเมลไม่สูญหาย |

#### สรุปเปรียบเทียบ TCP vs UDP (Observation Analysis)

| คุณสมบัติ | TCP | UDP |
| :--- | :--- | :--- |
| **การเชื่อมต่อ** | Connection-oriented (ต้องทำ 3-Way Handshake) | Connectionless (ส่งทันที ไม่ต้อง Handshake) |
| **ความน่าเชื่อถือ** | สูง (มี Sequence Number, ACK, Flags) | ต่ำ (Best-effort ไม่มี Sequence/ACK) |
| **จุดเด่น** | เน้นความครบถ้วนของข้อมูล (Reliability) | เน้นความรวดเร็ว (Speed) |
| **ใช้งานใน Lab** | HTTP, FTP, Email (SMTP/POP3) | DNS |

---
