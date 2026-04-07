Siap. Di bawah ini saya buatkan **template notebook startup lengkap** untuk Colab dalam bentuk **urutan cell siap copy-paste**.

Template ini diasumsikan:
- Anda sudah backup project ke Google Drive
- project backup berada di:
  ```text
  /content/drive/MyDrive/ai_saas_builder_backup
  ```
- di dalamnya ada:
  - `builder/`
  - `workspace/`
  - `requirements.txt`

Template ini akan:
1. mount Google Drive
2. restore project
3. install dependency Python
4. install `cloudflared`
5. set OpenRouter API key
6. start builder server
7. sediakan helper build/revise/inspect/files/source

---

# CELL 1 — Mount Google Drive

```python
from google.colab import drive
drive.mount('/content/drive')
```

---

# CELL 2 — Restore project dari Google Drive ke `/content`

```python
import shutil
from pathlib import Path

SRC_ROOT = Path("/content/drive/MyDrive/ai_saas_builder_backup")
DST_ROOT = Path("/content")

items_to_restore = ["builder", "workspace", "requirements.txt"]

for item in items_to_restore:
    src = SRC_ROOT / item
    dst = DST_ROOT / item

    if not src.exists():
        print(f"⚠️ Tidak ada di Drive: {src}")
        continue

    if dst.exists():
        if dst.is_dir():
            shutil.rmtree(dst)
        else:
            dst.unlink()

    if src.is_dir():
        shutil.copytree(src, dst)
    else:
        shutil.copy2(src, dst)

    print(f"✅ Restore: {src} -> {dst}")

print("🎉 Restore selesai")
```

---

# CELL 3 — Verifikasi hasil restore

```python
!echo "=== builder ==="
!ls -R /content/builder | head -100

!echo "\n=== workspace ==="
!ls -R /content/workspace | head -100

!echo "\n=== requirements.txt ==="
!cat /content/requirements.txt
```

---

# CELL 4 — Install dependency Python

```python
!pip install -r /content/requirements.txt
```

---

# CELL 5 — Install Cloudflare Tunnel (`cloudflared`)

```python
!wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
!dpkg -i cloudflared-linux-amd64.deb
!cloudflared --version
```

---

# CELL 6 — Set OpenRouter API key

```python
import os
from getpass import getpass

os.environ["OPENROUTER_API_KEY"] = getpass("Masukkan OpenRouter API Key: ")
print("✅ OPENROUTER_API_KEY terset:", bool(os.getenv("OPENROUTER_API_KEY")))
```

---

# CELL 7 — Start builder server di background

```python
import subprocess
import time
import requests

server_process = subprocess.Popen(
    ["uvicorn", "builder.app:app", "--host", "0.0.0.0", "--port", "7000"]
)

time.sleep(5)

r = requests.get("http://127.0.0.1:7000/")
print("✅ Builder aktif:", r.json())
print("PID:", server_process.pid)
```

---

# CELL 8 — Set base URL builder

```python
BUILDER_URL = "http://127.0.0.1:7000"
print("✅ BUILDER_URL =", BUILDER_URL)
```

---

# CELL 9 — Helper functions: build, revise, inspect, files, source

```python
import time
import json
import requests

def build_app(task: str, base_url: str = "http://127.0.0.1:7000", poll_interval: int = 5, max_wait: int = 600):
    print("📨 Submit task ke:", base_url)
    print("📝 TASK:", task)

    resp = requests.post(f"{base_url}/build", json={"task": task})
    resp.raise_for_status()

    job = resp.json()
    job_id = job["job_id"]

    print("🆔 JOB ID:", job_id)

    start_time = time.time()

    while True:
        status_resp = requests.get(f"{base_url}/build/{job_id}")
        status_resp.raise_for_status()
        data = status_resp.json()

        print("STATUS:", data["status"], "|", data.get("message"))

        if data["status"] in ["completed", "failed", "stopped"]:
            break

        if time.time() - start_time > max_wait:
            raise TimeoutError(f"Job timeout setelah {max_wait} detik")

        time.sleep(poll_interval)

    result_resp = requests.get(f"{base_url}/build/{job_id}/result")
    result_resp.raise_for_status()
    result = result_resp.json()

    print("\\n📦 RESULT:")
    print(json.dumps(result, indent=2, ensure_ascii=False))

    if result.get("status") == "completed":
        print("\\n🌍 Generated app URL:", result["url"])
        print("📘 Docs:", result["url"] + "/docs")

    return {
        "job_id": job_id,
        "result": result
    }

def revise_app(base_job_id: str, instruction: str, base_url: str = "http://127.0.0.1:7000", poll_interval: int = 5, max_wait: int = 600):
    print("🛠️ Base job:", base_job_id)
    print("📝 Instruction:", instruction)

    resp = requests.post(
        f"{base_url}/build/{base_job_id}/revise",
        json={"instruction": instruction}
    )
    resp.raise_for_status()

    job = resp.json()
    new_job_id = job["job_id"]

    print("🆕 Revision job ID:", new_job_id)

    start_time = time.time()

    while True:
        status_resp = requests.get(f"{base_url}/build/{new_job_id}")
        status_resp.raise_for_status()
        data = status_resp.json()

        print("STATUS:", data["status"], "|", data.get("message"))

        if data["status"] in ["completed", "failed", "stopped"]:
            break

        if time.time() - start_time > max_wait:
            raise TimeoutError(f"Revision timeout setelah {max_wait} detik")

        time.sleep(poll_interval)

    result_resp = requests.get(f"{base_url}/build/{new_job_id}/result")
    result_resp.raise_for_status()
    result = result_resp.json()

    print("\\n📦 REVISION RESULT:")
    print(json.dumps(result, indent=2, ensure_ascii=False))

    if result.get("status") == "completed":
        print("\\n🌍 Revised app URL:", result["url"])
        print("📘 Docs:", result["url"] + "/docs")

    return {
        "job_id": new_job_id,
        "result": result
    }

def inspect_job(job_id: str, base_url: str = "http://127.0.0.1:7000"):
    r = requests.get(f"{base_url}/build/{job_id}/inspect")
    print("STATUS:", r.status_code)
    data = r.json()
    print(json.dumps(data, indent=2, ensure_ascii=False))
    return data

def list_job_files(job_id: str, base_url: str = "http://127.0.0.1:7000"):
    r = requests.get(f"{base_url}/build/{job_id}/files")
    print("STATUS:", r.status_code)
    data = r.json()
    print(json.dumps(data, indent=2, ensure_ascii=False))
    return data

def get_job_source(job_id: str, filename: str, base_url: str = "http://127.0.0.1:7000"):
    r = requests.get(f"{base_url}/build/{job_id}/source/{filename}")
    print("STATUS:", r.status_code)
    data = r.json()
    print(json.dumps(data, indent=2, ensure_ascii=False)[:5000])
    return data

def list_all_jobs(base_url: str = "http://127.0.0.1:7000"):
    r = requests.get(f"{base_url}/jobs")
    print("STATUS:", r.status_code)
    data = r.json()
    print(json.dumps(data, indent=2, ensure_ascii=False))
    return data
```

---

# CELL 10 — Cek jobs yang sudah tersimpan

```python
list_all_jobs()
```

---

# CELL 11 — Contoh build app baru

```python
build_info = build_app(
    "Buat API todo sederhana dengan endpoint create todo, list todo, dan delete todo",
    base_url=BUILDER_URL
)
```

---

# CELL 12 — Contoh inspect hasil build

```python
job_id = build_info["job_id"]
inspect_data = inspect_job(job_id, base_url=BUILDER_URL)
```

---

# CELL 13 — Contoh lihat daftar file hasil build

```python
list_job_files(job_id, base_url=BUILDER_URL)
```

---

# CELL 14 — Contoh lihat source file `main.py`

```python
get_job_source(job_id, "main.py", base_url=BUILDER_URL)
```

---

# CELL 15 — Contoh revisi app lama

Ganti `job_id` dengan job yang ingin direvisi.

```python
revision_info = revise_app(
    base_job_id=job_id,
    instruction="Tambahkan endpoint PUT /todos/{todo_id} untuk update todo, dan tambahkan GET /health",
    base_url=BUILDER_URL
)
```

---

# CELL 16 — Inspect hasil revisi

```python
revised_job_id = revision_info["job_id"]
inspect_job(revised_job_id, base_url=BUILDER_URL)
```

---

# CELL 17 — Lihat file hasil revisi

```python
list_job_files(revised_job_id, base_url=BUILDER_URL)
```

---

# CELL 18 — Lihat source `main.py` hasil revisi

```python
get_job_source(revised_job_id, "main.py", base_url=BUILDER_URL)
```

---

# CELL 19 — Backup ulang project ke Google Drive setelah ada perubahan

Ini penting agar hasil build/revisi terbaru ikut tersimpan.

```python
import shutil
from pathlib import Path

SRC_ROOT = Path("/content")
DST_ROOT = Path("/content/drive/MyDrive/ai_saas_builder_backup")

items_to_backup = ["builder", "workspace", "requirements.txt"]

DST_ROOT.mkdir(parents=True, exist_ok=True)

for item in items_to_backup:
    src = SRC_ROOT / item
    dst = DST_ROOT / item

    if not src.exists():
        print(f"⚠️ Tidak ditemukan: {src}")
        continue

    if dst.exists():
        if dst.is_dir():
            shutil.rmtree(dst)
        else:
            dst.unlink()

    if src.is_dir():
        shutil.copytree(src, dst)
    else:
        shutil.copy2(src, dst)

    print(f"✅ Backup: {src} -> {dst}")

print("🎉 Backup ke Google Drive selesai")
```

---

# CELL 20 — Stop builder server jika sudah selesai

```python
try:
    server_process.terminate()
    print("🛑 Builder server dihentikan")
except Exception as e:
    print("⚠️ Gagal menghentikan server:", e)
```

---

# Catatan penting
## 1. URL hasil generated app lama mungkin mati
Walaupun `jobs.json` dan source code dipulihkan dari Drive, tunnel lama `trycloudflare.com` bisa saja sudah tidak aktif lagi setelah runtime Colab mati.

Tapi:
- source code tetap ada ✅
- file workspace tetap ada ✅
- revise tetap bisa ✅

## 2. Build/revise akan membuat URL baru
Setelah job baru selesai, generated app akan mendapat Cloudflare URL baru.

## 3. Kalau helper ingin lebih permanen
Nanti helper functions bisa dipindah ke file Python tersendiri, misalnya:
```text
builder/notebook_helpers.py
```
supaya tidak perlu copy-paste setiap kali.

---

# Rekomendasi pemakaian harian
Kalau besok Anda mulai lagi, urutannya cukup:

- Cell 1 sampai 10 → setup
- lalu pakai Cell 11 dst sesuai kebutuhan
- terakhir Cell 19 untuk backup

---

Kalau mau, saya bisa lanjut bantu buatkan **versi yang lebih rapi lagi**, misalnya:
- satu cell helper backup/restore
- satu cell helper build/revise/inspect
- atau file `notebook_helpers.py` agar notebook jadi lebih singkat.