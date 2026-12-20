# 分段生成 → 拼接 → 验证工作流

## 拆段
- 默认总长 20–30 秒（2–3 段 × ±10 秒，省生成额度；见 SKILL.md SAJAGAT 规则 11），超过 30 秒仅当用户明确要求。
- 按节拍拆，每段 ≤10 秒，每段 2-3 个镜头。
- 每段提示词段首声明接续关系（见 prompt-template.md 多段模板）。

## 生成
- 第 1 段正常生成，记下返回的 `snapshot_id`。
- 第 N+1 段传入 `resume_from_snapshot_id = 第 N 段的 snapshot_id`，不重传参考图。
- 确认每段尺寸一致（ffprobe 查 width/height），不一致不拼。

## 生成 — METODE SAJAGAT (mengikat, menggantikan baris "tidak meneruskan gambar referensi" di atas)
- Segmen N+1 diberi DUA kunci: (a) frame terakhir segmen N sebagai gambar input, dan (b) `resume_from_snapshot_id` segmen N.
- Ekstrak frame terakhir: `ffmpeg -y -loglevel error -sseof -0.3 -i segN.mp4 -vframes 1 segN_last.png`
- Setiap segmen diakhiri pose stabil menghadap kamera; prompt segmen berikutnya memerintahkan mulai persis dari gambar frame-akhir itu.
- Deskripsi karakter verbatim di semua segmen; tanpa musik (SKILL.md aturan 4); format portrait 9:16 (aturan 9).

## 拼接 — METODE SAJAGAT (crossfade, bukan potong langsung)
```bash
# Contoh 3 segmen; fade 0,6 detik di kedua sambungan.
# offset sambungan = titik mulai fade pada garis waktu kumulatif.
ffmpeg -i seg1.mp4 -i seg2.mp4 -i seg3.mp4 -filter_complex \
"[0:v][1:v]xfade=transition=fade:duration=0.6:offset=9.4[v1];[v1][2:v]xfade=transition=fade:duration=0.6:offset=18.8[vout];[0:a][1:a]acrossfade=d=0.6[a1];[a1][2:a]acrossfade=d=0.6[aout]" \
-map "[vout]" -map "[aout]" -c:v libx264 -crf 18 -preset medium -c:a aac -b:a 128k <nama>-full.mp4
ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1 <nama>-full.mp4
```
- Offset sambungan berikutnya = (durasi kumulatif setelah fade sebelumnya) − durasi fade sambungan itu. Total durasi menyusut sebesar total overlap.
- Jika frame tengah suatu transisi menunjukkan ghosting dobel (pose sambungan meleset): pendekkan fade sambungan itu saja menjadi 0,3 detik (geser offset-nya), jangan ganti jenis transisi.
- Hard concat `-c copy` hanya untuk arsip/draft internal, bukan kiriman final.

## 验证
- 每段 `bin/extract_frames.py <段文件> 3` 抽 3 帧看：人物/服装/场景是否吃进提示词。
- 全片在每个段交界 ±1 秒、每个关键节拍点抽帧：查换脸、服装跳变、场景断裂。
- 写结论：吃进项 / 偏差项 / 偏差原因推测；音频与动态细节列入"待用户终验"。

## 交付
- 分段文件保留（用户可能要单看某段），拼接成片为主交付。
- 统一放在 `workspace/prompt-experiments/<日期>/`，命名：`<主题>-segN.mp4` / `<主题>-full.mp4`。
