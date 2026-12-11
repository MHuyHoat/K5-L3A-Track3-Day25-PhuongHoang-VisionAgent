# Việc còn lại cho Khải — Chốt nộp Lab 25

## Tình trạng hiện tại
- **Đức Anh:** Đã sửa xong `submission/report.md` (mục 3 & mục 7) và push lên `main` (commit `ecfca1d`).
- **Hoạt:** Không cần làm thêm việc code/Git nào nữa.
- **Khải:** Chỉ còn 1 việc duy nhất — cập nhật lại `converted_box_norm1000` và `iou_with_gold` trong `submission/convention_probe.json` (hiện đang là `null` và `0.0` vì lần chạy `probe` trước khi hoàn thiện `converter.py`).

> **Không cần bật Google Colab.** Tuyệt đối **không sửa** `submission/raw_traces.jsonl` (tránh gãy hash chain) và **không để file thừa** trong thư mục `submission/`.

---

## Các bước thực hiện (~3 phút)

### 1. Kéo bản mới nhất từ `main`
```bash
git pull origin main
```

### 2. Cập nhật `submission/convention_probe.json` bằng `submission/converter.py`
Chạy lệnh sau ở thư mục gốc repo (tính lại `converted_box_norm1000` và `iou_with_gold` từ đúng 3 `raw_box` của 3 trace probe đã có):

```bash
python -c "import json, pathlib, sys; sys.path.insert(0, 'src'); from run_lab import load_converter; from lab25.geometry import iou; sub = pathlib.Path('submission'); conv = load_converter(sub); p = sub / 'convention_probe.json'; data = json.loads(p.read_text(encoding='utf-8')); [im.update(converted_box_norm1000=(c := conv.to_standard_box(im['raw_box'], im['img_w'], im['img_h']) if im.get('raw_box') else None), iou_with_gold=(round(iou(c, im['gold_box_norm1000']), 4) if c else 0.0)) for im in data['images']]; p.write_text(json.dumps(data, indent=2, ensure_ascii=False), encoding='utf-8'); print('Updated OK:', [(i['image_id'], i['iou_with_gold']) for i in data['images']])"
```

Kết quả in ra phải là:
`Updated OK: [('probe_damage', 0.9542), ('probe_invoice', 0.9148), ('probe_pod', 0.4432)]`

### 3. Kiểm tra lại trước khi push
```bash
python src/run_lab.py check
pytest tests/test_public.py
git status
```

Đảm bảo:
- `run_lab.py check` in `=> OK`
- `pytest tests/test_public.py` pass **23/23**
- Thư mục `submission/` có **đúng 11 mục**, không có `submission/__pycache__/`

### 4. Xoá file checklist này, commit & push lên `main`
```bash
git rm TODO_KHAI.md
git add submission/convention_probe.json
git commit -m "fix(probe): populate converted boxes and IoU in convention_probe.json"
git push origin main
git rev-parse HEAD
```

### 5. Gửi SHA chốt vào nhóm để cùng nộp LMS
- Copy chuỗi **commit SHA** in ra ở lệnh `git rev-parse HEAD` gửi cho Đức Anh và Hoạt.
- Mở link `https://github.com/MHuyHoat/K5-L3A-Track3-Day25-PhuongHoang-VisionAgent` bằng cửa sổ ẩn danh để chắc repo đang **Public** và đã lên commit mới nhất.
- **Cả 3 người (Khải, Đức Anh, Hoạt)** tự nộp link repo + **cùng commit SHA cuối đó** lên LMS trước **23h59 hôm nay (UTC+7)**.
