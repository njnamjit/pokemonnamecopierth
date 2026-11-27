# 🎮 DEX-COPY | เครื่องมือค้นหาและคัดลอกรายชื่อโปเกมอนภาษาไทย

![DEX-COPY Banner](https://img.shields.io/badge/Pokemon-Thai_Dex_Copy-FF0000?style=for-the-badge&logo=pokemon&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**DEX-COPY** เป็นเว็บแอปพลิเคชันที่ช่วยให้ผู้ใช้งานสามารถค้นหา กรอง และคัดลอกรายชื่อโปเกมอนภาษาไทยตั้งแต่ Gen 1 ถึง Gen 9 ได้อย่างรวดเร็ว สะดวก และปรับแต่งรูปแบบข้อความ (Output Format) ได้หลากหลาย เหมาะสำหรับการนำข้อมูลไปใช้งานต่อในโปรแกรม/โปรเจกต์อื่นๆ

---

![ตัวอย่างหน้าเว็บ Pokédex](./preview.png)

## ✨ คุณสมบัติเด่น (Features)

* 🔍 **Filter Input (ระบบตัวกรองที่หลากหลาย):**
  * **Generation:** เลือกกรองตามรุ่นโปเกมอน (Gen 1 - Gen 9)
  * **Search Name:** ค้นหาด้วยชื่อภาษาไทย
  * **ID Range:** กำหนดช่วงหมายเลข ID (เช่น 1 - 151)
  * **Class:** แยกประเภทระหว่าง *เฉพาะระดับตำนาน* หรือ *โปเกมอนทั่วไป*
  * **Reset:** ปุ่มล้างตัวกรองทั้งหมดกลับสู่ค่าเริ่มต้นอย่างรวดเร็ว

* 📋 **Output Format (รูปแบบการคัดลอกที่หลากหลาย):**
  * **บรรทัดใหม่:** เรียงรายชื่อแยกบรรทัดลงมา
  * **คอมมา (,):** เชื่อมรายชื่อด้วยจุลภาค
  * **Pipe (|):** เชื่อมรายชื่อด้วยเส้นตั้ง
  * **Tab:** เว้นระยะด้วย Tab
  * **"Quotes":** ใส่เครื่องหมายอัญประกาศครอบชื่อ
  * **ID: "ชื่อ":** แสดงรูปแบบ ID คู่กับชื่อโปเกมอน

* ⚡ **One-Click Copy:** คัดลอกข้อมูลทั้งหมดลง Clipboard ได้ทันทีในคลิกเดียว

---

## 🚀 วิธีการใช้งาน (How to Use)

1. **เลือกตัวกรองข้อมูล:** กำหนดเงื่อนไขที่ต้องการ เช่น เลือก Gen 1 หรือค้นหาตามช่วง ID
2. **เลือกโปเกมอน:** คลิกเลือกรายชื่อโปเกมอนที่ต้องการในช่อง **RESULTS** (คลิกซ้ำเพื่อยกเลิก)
3. **ปรับรูปแบบข้อความ:** เลือก Output Format ด้านขวาเพื่อให้ได้รูปแบบการจัดวางที่ต้องการ
4. **คัดลอก:** กดปุ่ม **"คัดลอกรายชื่อทั้งหมด"** แล้วนำไปวาง (Paste) ใช้งานได้ทันที

---

## 🛠️ เทคโนโลยีที่ใช้ (Tech Stack)

* **HTML5:** โครงสร้างหน้าเว็บ
* **CSS3:** การจัดเลย์เอาต์และการตกแต่งสไตล์
* **JavaScript (Vanilla JS):** จัดการระบบ Filter, State การเลือกข้อมูล และการ Copy ข้อมูล

---

# Pokémon Thai Names API

API สาธารณะสำหรับดึงรายชื่อโปเกมอนภาษาไทย (Gen 1-9, ID 1-1025) ใช้ฟรี ไม่ต้องสมัคร ไม่ต้องใช้ API key

ข้อมูลชุดเดียวกับเว็บ [DEX-COPY](https://njnamjit.github.io/pokemonnamecopierth/) โดย Namjit

**Base URL**

```
https://njnamjit.github.io/pokemonnamecopierth/api/v1
```

## Endpoints

| Endpoint | รายละเอียด |
|---|---|
| `/pokemon/index.json` | โปเกมอนทั้งหมด (id, name, gen, isLegendary) |
| `/names.json` | เฉพาะชื่อไทย เป็นอาเรย์ของข้อความ |
| `/legendary.json` | เฉพาะระดับตำนาน (Legendary / Mythical) |
| `/generation/1.json` ถึง `/generation/9.json` | แยกตามเจเนอเรชัน |

ตัวอย่าง URL เต็ม

```
https://njnamjit.github.io/pokemonnamecopierth/api/v1/generation/1.json
```

## รูปแบบข้อมูล

```json
{
  "id": 25,
  "name": "พิคาชู",
  "gen": 1,
  "isLegendary": false
}
```

| ฟิลด์ | ชนิด | ความหมาย |
|---|---|---|
| `id` | number | เลขโปเกเด็กซ์แห่งชาติ |
| `name` | string | ชื่อภาษาไทย |
| `gen` | number | เจเนอเรชันที่ปรากฏตัวครั้งแรก (1-9) |
| `isLegendary` | boolean | `true` ถ้าเป็นระดับตำนาน (Legendary / Mythical) |

`/names.json` จะได้เป็นอาเรย์ชื่อล้วนๆ เช่น `["ฟุชิกิดาเนะ", "ฟุชิกิโซ", ...]` เรียงตามลำดับ ID

## ตัวอย่างการใช้งาน

### JavaScript

```js
const base = "https://njnamjit.github.io/pokemonnamecopierth/api/v1";

// โปเกมอนทั้งหมด
const pokemon = await fetch(`${base}/pokemon/index.json`).then(r => r.json());

// หาตัวเดียวตาม ID
const pikachu = pokemon.find(p => p.id === 25);
console.log(pikachu.name); // พิคาชู

// เฉพาะ Gen 3
const gen3 = await fetch(`${base}/generation/3.json`).then(r => r.json());
```

### Python

```python
import requests

BASE = "https://njnamjit.github.io/pokemonnamecopierth/api/v1"

pokemon = requests.get(f"{BASE}/pokemon/index.json").json()
names = [p["name"] for p in pokemon if p["gen"] == 1]
```

### ใช้คู่กับ PokéAPI (เพื่อดึงรูป)

`id` ตรงกับ ID ของ [PokéAPI](https://pokeapi.co/) จึงจับคู่ชื่อไทยกับข้อมูลหรือรูปจากที่นั่นได้

```js
const id = 25;
const th = pokemon.find(p => p.id === id);
const data = await fetch(`https://pokeapi.co/api/v2/pokemon/${id}`).then(r => r.json());

console.log(th.name, data.sprites.front_default);
```

## หมายเหตุ

- ไฟล์ทั้งหมดเป็น static JSON บน GitHub Pages รองรับ CORS เรียกจากเบราว์เซอร์ของเว็บอื่นได้
- ไม่มีการกรองด้วย query string (เช่น `?gen=1`) ให้ใช้ไฟล์แยกตาม Gen หรือโหลดทั้งหมดแล้วกรองเอง
- เมื่อมีการแก้ข้อมูล อาจใช้เวลาไม่กี่นาทีกว่า cache จะอัปเดต
- ถ้าพบชื่อผิดหรืออยากเสนอการแก้ไข เปิด Issue ใน repo นี้ได้เลย

## เครดิตและลิขสิทธิ์

- ชื่อภาษาไทยอ้างอิงจาก: _(ใส่แหล่งที่มา เช่น เกมภาษาไทยอย่างเป็นทางการ, Wiki ฯลฯ)_
- Pokémon และชื่อ Pokémon เป็นเครื่องหมายการค้าของ Nintendo, Creatures Inc. และ GAME FREAK inc.
- โปรเจกต์นี้เป็นโปรเจกต์ของแฟนคลับ ไม่เกี่ยวข้องและไม่ได้รับการรับรองจากเจ้าของลิขสิทธิ์

## ผู้จัดทำ

Namjit


---

<p align="center">
  <i>NJ NAMJIT</i>
</p>
