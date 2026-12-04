# คู่มือตั้งค่า Git Push → GitHub Webhook → Deploy อัตโนมัติ

เอกสารนี้สรุปขั้นตอนที่ทำให้ **push จากเครื่อง local แล้วเซิร์ฟเวอร์ดึงโค้ดเอง** ได้สำเร็จ  
อ้างอิงจากโปรเจกต์ TAVIS (`tavismsk`) — ปรับชื่อโดเมน / path / พอร์ตให้เข้ากับโปรเจกต์อื่นได้

---

## ภาพรวมการทำงาน

```text
[Local] git push
    ↓
[GitHub] origin/master  (หรือ main)
    ↓  POST push event
[Cloudflare]  (เมฆสีส้ม / Proxied)
    ↓  https://YOUR.DOMAIN/webhook
[Apache] ProxyPass /webhook → http://127.0.0.1:2095/
    ↓
[Python listener :2095]  ตรวจ event แล้วรัน deploy
    ↓
[Server app dir]  git fetch + reset --hard origin/master
                 (+ composer / migrate ตามสคริปต์)
```

**หลักสำคัญ:** `git push` ขึ้น GitHub **ไม่ได้** อัปเดตไฟล์บนเซิร์ฟเวอร์เอง  
ต้องมี webhook (หรือ SSH เข้าไปรัน `deploy.sh`) จึงจะได้โค้ดใหม่บน production

---

## ค่าตัวอย่างจากโปรเจกต์นี้ (อ้างอิง)

| รายการ | ค่าที่ใช้แล้วได้ |
|--------|------------------|
| Repo | `https://github.com/atomstam/tavismsk.git` |
| Branch | `master` |
| โดเมนเว็บ | `tavis.spmmsk.go.th` |
| Webhook URL (แนะนำ) | `https://tavis.spmmsk.go.th/webhook` |
| DocumentRoot | `/home/tavisspmmsk/public_html` |
| Listener | Python BaseHTTP บน `127.0.0.1:2095` |
| Deploy script | `scripts/deploy.sh` |
| Cloudflare | เมฆสีส้ม + SSL mode **Full** |

สำหรับโปรเจกต์ใหม่ ให้แทนที่ด้วยตัวแปรด้านล่าง:

```text
REPO_URL=https://github.com/ORG/REPO.git
BRANCH=master
DOMAIN=app.example.go.th
WEBROOT=/home/USER/public_html
LISTEN_PORT=2095
WEBHOOK_PATH=/webhook
```

---

## 1) Local (เครื่องพัฒนา)

### 1.1 Clone / remote

```bash
cd /path/to/project
git remote -v
# origin ควรชี้ไป GitHub ที่ใช้จริง
```

### 1.2 สิ่งที่ต้อง ignore (อย่า push)

ใส่ใน `.gitignore` อย่างน้อย:

```gitignore
.env
/vendor/
/storage/logs/*
/storage/cache/*
/storage/backups/*
/storage/tmp/*
/public/uploads/**
!/public/uploads/.htaccess
.DS_Store
```

`.env` ของ local กับ production **คนละไฟล์** — อย่าให้ local ทับ production

### 1.3 ทดสอบ deploy marker (ทางเลือก)

แก้ข้อความชั่วคราวบนหน้าแรก → commit → push  
แล้วดูว่าเว็บจริงเปลี่ยนตามหรือไม่ = ยืนยันว่า webhook ทำงาน

### 1.4 Push

```bash
git add -A   # เฉพาะไฟล์ที่ตั้งใจ
git commit -m "ข้อความสั้น ๆ"
git push origin master
```

หลัง push ให้ไปดู **GitHub → Settings → Webhooks → Recent deliveries** ว่าได้ `200`

---

## 2) GitHub

### 2.1 สร้าง Webhook

ไปที่ repo → **Settings → Webhooks → Add webhook**

| ช่อง | ค่าที่แนะนำ |
|------|-------------|
| Payload URL | `https://DOMAIN/webhook` |
| Content type | `application/json` |
| Secret | สตริงสุ่มยาว (เก็บไว้ใน listener ด้วย) |
| SSL verification | Enable (เมื่อใช้ `https://` ผ่าน Cloudflare) |
| Which events | Just the **push** event |
| Active | ☑ |

### 2.2 ทำไมควรใช้ `https://` ไม่ใช่ `http://`

- ถ้าโดเมนเป็นเมฆสีส้ม + เปิด Always Use HTTPS  
  GitHub ยิง `http://.../webhook` แล้วเจอ **301 → https**  
  **GitHub ไม่ตาม redirect** → listener ไม่ได้รับ event
- ทางที่เสถียร: ตั้ง Payload URL เป็น **`https://DOMAIN/webhook`**  
  และให้ Apache vhost **พอร์ต 443** มี `ProxyPass /webhook` ด้วย

### 2.3 ตรวจหลังตั้งค่า

1. กด **Recent Deliveries → Ping** (หรือ Redeliver)
2. Response ต้องเป็น **HTTP 200** และ body ประมาณ `OK` (จาก Python)
3. ถ้าได้ `301` / `404` / หน้า PHP «ไม่พบหน้า» = ยังไม่ถึง listener

---

## 3) Server (ต้นทาง / origin)

ตัวอย่างสแต็กที่ได้ใช้: FreeBSD + Apache 2.4 + PHP-FPM + Python 3

### 3.1 โฟลเดอร์เว็บต้องเป็น git clone

ครั้งแรกบนเซิร์ฟเวอร์:

```bash
# ตัวอย่าง — ปรับ path ให้ตรงโฮสต์
cd /home/USER
# ถ้ายังไม่มี clone:
# git clone https://github.com/ORG/REPO.git public_html
# หรือ init ในโฟลเดอร์เดิมแล้ว add remote

cd /home/USER/public_html
git remote -v
git status
git branch -vv
```

สร้าง `.env` ของ production **บนเซิร์ฟเวอร์เท่านั้น** (คัดจาก `.env.example`):

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://DOMAIN
DB_HOST=127.0.0.1
DB_DATABASE=...
DB_USERNAME=...
DB_PASSWORD=...
```

อย่า commit `.env`

### 3.2 สคริปต์ deploy (`scripts/deploy.sh`)

แนวทางที่ใช้กับโปรเจกต์นี้:

- `git pull --ff-only` หรือ `git fetch` + `git reset --hard origin/BRANCH`
- `composer install --no-dev` (ถ้ามี)
- สร้างโฟลเดอร์ storage / uploads + สิทธิ์เขียน
- **ห้าม** ทับ `.env` และ **ห้าม** import ฐานข้อมูลทับของ production
- รัน migration / seed เฉพาะที่ปลอดภัย

ตัวอย่างแกนหลัก:

```sh
#!/bin/sh
set -e
cd "$(dirname "$0")/.."

if [ ! -f .env ]; then
  echo "Missing .env on server"
  exit 1
fi

git fetch --all
git reset --hard "origin/master"

if command -v composer >/dev/null 2>&1; then
  composer install --no-dev --no-interaction --prefer-dist
fi

mkdir -p storage/logs storage/cache storage/sessions storage/tmp public/uploads
chmod -R u+rwX storage public/uploads 2>/dev/null || true

echo "Deploy finished"
```

สิทธิ์รัน:

```bash
chmod +x scripts/deploy.sh
```

### 3.3 Python webhook listener (พอร์ต 2095)

แนวคิดที่ได้ผล:

- ฟังเฉพาะ `127.0.0.1:2095` (ไม่เปิดออกเน็ตตรง)
- รับ `POST` จาก Apache ที่ proxy มา
- ตรวจ `X-GitHub-Event` (`ping` → ตอบ OK, `push` → รัน deploy)
- ถ้ามี Secret: ตรวจ `X-Hub-Signature-256`
- ตอบ `200` + body สั้น ๆ (`OK`) เร็ว — งาน deploy รันในพื้นหลังได้

โครงร่างตัวอย่าง (ปรับ path / secret เอง):

```python
#!/usr/bin/env python3
"""Minimal GitHub webhook → deploy listener (ตัวอย่าง)."""
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import hashlib, hmac, json, os, subprocess, threading

HOST, PORT = "127.0.0.1", 2095
SECRET = os.environ.get("GITHUB_WEBHOOK_SECRET", "").encode()
APP_DIR = "/home/USER/public_html"
DEPLOY = ["sh", "scripts/deploy.sh"]

def verify(sig_header: str, body: bytes) -> bool:
    if not SECRET:
        return True  # แนะนำให้ตั้ง SECRET จริง
    if not sig_header.startswith("sha256="):
        return False
    expect = "sha256=" + hmac.new(SECRET, body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expect, sig_header)

def run_deploy():
    subprocess.run(DEPLOY, cwd=APP_DIR, check=False)

class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        length = int(self.headers.get("Content-Length", "0"))
        body = self.rfile.read(length)
        if not verify(self.headers.get("X-Hub-Signature-256", ""), body):
            self.send_response(401); self.end_headers(); self.wfile.write(b"bad sig"); return
        event = self.headers.get("X-GitHub-Event", "")
        if event == "push":
            threading.Thread(target=run_deploy, daemon=True).start()
        self.send_response(200); self.end_headers(); self.wfile.write(b"OK")
    def log_message(self, fmt, *args):
        print("[webhook]", fmt % args)

if __name__ == "__main__":
    ThreadingHTTPServer((HOST, PORT), Handler).serve_forever()
```

ให้รันค้างด้วย `daemon` / `supervisord` / `rc.d` / `screen` ตามโฮสต์  
ตรวจว่าฟังอยู่:

```bash
sockstat -l | grep 2095
# หรือ
curl -sS -X POST http://127.0.0.1:2095/ -H 'X-GitHub-Event: ping' --data '{}'
```

### 3.4 Apache VirtualHost — สำคัญมาก

`ProxyPass /webhook` ต้องมีทั้งที่ทราฟฟิกจริงจะเข้า (มักต้องมีบน **443** ด้วยเมื่อใช้ HTTPS webhook)

ตัวอย่าง (พอร์ต 80 และ 443):

```apache
<VirtualHost *:80>
    ServerName DOMAIN
    DocumentRoot "/home/USER/public_html/public"

    ProxyPreserveHost On
    ProxyPass        /webhook http://127.0.0.1:2095/
    ProxyPassReverse /webhook http://127.0.0.1:2095/
</VirtualHost>

<VirtualHost *:443>
    ServerName DOMAIN
    DocumentRoot "/home/USER/public_html/public"
    SSLEngine on
    # SSLCertificateFile / ...
    # SSLCertificateKeyFile / ...

    ProxyPreserveHost On
    ProxyPass        /webhook http://127.0.0.1:2095/
    ProxyPassReverse /webhook http://127.0.0.1:2095/
</VirtualHost>
```

หมายเหตุ:

- โหลดโมดูล `proxy` / `proxy_http` ให้พร้อม
- DocumentRoot ชี้ไปที่โฟลเดอร์ `public/` ของแอป (ถ้าเป็น PHP MVC แบบนี้)
- หลังแก้คอนฟิก: `apachectl configtest` แล้ว reload
- **อย่า** ปล่อยให้ `/webhook` ตกเข้า PHP router → จะได้หน้า 404 ของแอป

ทดสอบจากเซิร์ฟเวอร์:

```bash
curl -sS -D - -o - -X POST http://127.0.0.1/webhook \
  -H 'Host: DOMAIN' -H 'X-GitHub-Event: ping' --data '{"zen":"x"}'
```

ควรได้ `200` จาก Python ไม่ใช่ HTML ของแอป

### 3.5 Firewall

- เปิด **80/443** จากเน็ต (หรือจาก Cloudflare เท่านั้น — แนะนำ)
- **ไม่ต้อง** เปิด `2095` ออกเน็ต (ฟัง loopback พอ)
- ถ้าจะล็อก origin: อนุญาตเฉพาะ IP ของ Cloudflare

---

## 4) Cloudflare

### 4.1 DNS

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | `app` (หรือ `@`) | IP สาธารณะของเซิร์ฟเวอร์ | **Proxied (เมฆสีส้ม)** |

- เมฆ**เทา** = ผู้ใช้เจอใบรับรองบนเครื่องตรง ๆ (self-signed มักพังในเบราว์เซอร์)
- เมฆ**ส้ม** = ผู้ใช้ได้ใบรับรองของ Cloudflare; origin ใช้ self-signed ได้ถ้า SSL mode ถูกต้อง

### 4.2 SSL/TLS

| ตั้งค่า | ค่าที่แนะนำ |
|---------|-------------|
| Encryption mode | **Full** (ต้นทางมี HTTPS self-signed ได้) หรือ **Full (strict)** ถ้ามีใบรับรองที่ถูกต้องบน origin |
| Always Use HTTPS | On (สำหรับหน้าเว็บ) |

### 4.3 ให้ webhook ผ่านได้เมื่อใช้ HTTPS

**ทางที่แนะนำ (เสถียรที่สุด):**

1. GitHub Payload URL = `https://DOMAIN/webhook`
2. Apache **พอร์ต 443** มี `ProxyPass /webhook → 127.0.0.1:2095`
3. Cloudflare ส่ง HTTPS ไป origin 443 ตามปกติ

**ทางสำรอง (HTTP webhook):**

ถ้ายังใช้ `http://DOMAIN/webhook` และมี Always Use HTTPS ทั้งโซน:

สร้าง **Configuration Rule** ในโซนที่ถูกต้อง (ชื่อโดเมนเดียวกับ Payload URL):

1. Rules → Overview → Create rule → **Configuration Rule**
2. ชื่อเช่น `webhook stay http`
3. Expression:

```text
(http.host eq "DOMAIN" and starts_with(http.request.uri.path, "/webhook"))
```

4. Then → **Always Use HTTPS = Off**
5. Deploy

ข้อผิดพลาดที่เจอบ่อย: สร้างกฎในโซนโดเมนอื่น (เช่น `thaiedu.in.th` แต่ webhook ชี้ `spmmsk.go.th`) → กฎไม่มีผล

### 4.4 ตรวจว่าผ่าน Cloudflare

```bash
curl -sSI https://DOMAIN/ | grep -iE 'server:|cf-ray|HTTP/'
# ควรเห็น Server: cloudflare และ CF-RAY
```

---

## 5) ลำดับเปิดระบบครั้งแรก (เช็กลิสต์)

ทำตามลำดับนี้จะลดรอบแก้พลาด:

1. [ ] เซิร์ฟเวอร์: git clone + `.env` production พร้อม
2. [ ] เซิร์ฟเวอร์: `scripts/deploy.sh` รันมือได้สำเร็จ
3. [ ] เซิร์ฟเวอร์: Python listener ฟัง `127.0.0.1:2095`
4. [ ] Apache: `ProxyPass /webhook` บน **80 และ 443**
5. [ ] Cloudflare: เมฆสีส้ม + SSL Full
6. [ ] GitHub: webhook `https://DOMAIN/webhook` + push event + secret
7. [ ] GitHub Ping ได้ **200**
8. [ ] Local: แก้ marker เล็กน้อย → commit → push
9. [ ] Recent deliveries = 200 และหน้าเว็บจริงเปลี่ยนตาม marker

---

## 6) ปัญหาที่เจอบ่อย (จากเคสจริง)

| อาการ | สาเหตุ | แก้ |
|-------|--------|-----|
| Push แล้วเว็บไม่เปลี่ยน | ไม่มี webhook / listener ไม่รัน / deploy ไม่ถูกเรียก | ดู Recent deliveries + log listener |
| Delivery `301` | Always Use HTTPS บังคับ `http` → `https` และ GitHub ไม่ตาม | ใช้ URL `https://` หรือ Configuration Rule ปิด HTTPS เฉพาะ `/webhook` |
| Delivery `404` หน้า PHP | vhost 443 ไม่มี ProxyPass → ตกเข้าแอป | ใส่ ProxyPass บน 443 |
| `This hook has never been triggered` | ยังไม่มี push/ping หลังสร้าง/แก้ URL | กด Ping แล้วค่อย push |
| HTTPS เว็บพัง / ใบรับรองผิดโดเมน | เมฆเทา + ใบรับรอง origin ไม่ตรงชื่อ | เปิดเมฆส้ม |
| กฎ Cloudflare ไม่ทำงาน | สร้างผิดโซนโดเมน | ทำกฎในโซนเดียวกับ host ของ webhook |
| LAN ภายในยังไม่ผ่าน Cloudflare | DNS ภายในชี้ IP เครื่องตรง | แยก dual-DNS หรือยอมรับพฤติกรรมนี้ |
| `.env` บนเซิร์ฟเวอร์ถูกทับ | สคริปต์ copy จาก example / sync จาก local | deploy ห้ามแตะ `.env` |
| SSH เข้าเซิร์ฟเวอร์ไม่ได้ | ใช้ webhook เป็นช่อง deploy หลัก | ตรวจ listener ให้ค้างและ reliable |

---

## 7) คำสั่งตรวจด่วน

```bash
# จากเน็ต / เครื่องพัฒนา
curl -sS -D - -o /tmp/wh.out -X POST "https://DOMAIN/webhook" \
  -H "Content-Type: application/json" \
  -H "X-GitHub-Event: ping" \
  --data '{"zen":"test"}'
# ต้องได้ HTTP/2 200 หรือ HTTP/1.1 200 และ body OK

# เทียบว่าหน้าแรกอัปเดตหรือยัง
curl -sS "https://DOMAIN/" | grep -o 'ข้อความบน hero ที่คาดหวัง'
```

บนเซิร์ฟเวอร์:

```bash
cd /home/USER/public_html
git log -1 --oneline
git status -sb
sh scripts/deploy.sh
```

---

## 8) นำแบบนี้ไปใช้กับโปรเจกต์อื่น

1. คัดลอกไฟล์นี้ไปไว้ใน repo ใหม่ (เช่น `db/` หรือ `docs/`)
2. แทนที่ `DOMAIN` / `REPO` / `WEBROOT` / พอร์ต listener
3. คัดลอกแนว `deploy.sh` + listener + Apache ProxyPass
4. ตั้ง Cloudflare + GitHub ตามตารางด้านบน
5. ทดสอบด้วย Ping → push marker → ตรวจเว็บจริง

อย่าคัดลอก **secret / รหัสผ่าน / `.env`** ข้ามโปรเจกต์

---

## 9) สรุปสั้น

1. Local push → GitHub  
2. GitHub POST → `https://DOMAIN/webhook`  
3. Cloudflare (เมฆส้ม) ส่งต่อไป origin  
4. Apache ProxyPass → Python `:2095`  
5. Listener รัน `deploy.sh` → `git reset --hard origin/BRANCH`  
6. เว็บ production ได้โค้ดชุดเดียวกับ GitHub

ถ้าขาดข้อใดข้อหนึ่งในห่วงโซ่นี้ push จะขึ้น GitHub แต่เซิร์ฟเวอร์จะไม่อัปเดต

---

*อัปเดตล่าสุดจากประสบการณ์ตั้งค่า TAVIS (`tavis.spmmsk.go.th`) ให้ webhook ทำงานได้สำเร็จ — เก็บไว้ใช้ซ้ำกับโปรเจกต์อื่น*
