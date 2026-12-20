---
name: "SAJAGAT-VIDEO-CREATOR-TIKTOK"
version: "1.1.0"
description: "SAJAGAT Video Creator for TikTok — production workflow for built-in AI video generation: six-part prompts shown to and approved by the user first, verbatim character descriptions, last-frame + snapshot continuity chaining, no-music default, crossfade joins, frame verification, and multi-character lip discipline (only the speaker's mouth moves). Built on the muse-video-prompt-skill workflow (MIT), extended with the SAJAGAT locked rules, which bind ANY agent/user using this skill."
---

# SAJAGAT VIDEO CREATOR — TikTok

> Basis: Muse Video Studio workflow (muse-video-prompt-skill, MIT) — dipertahankan apa adanya di bawah.
> Lapisan SAJAGAT: bagian "ATURAN TERKUNCI SAJAGAT" adalah tambahan yang mengikat. Jika ada konflik antara aturan asli dan aturan terkunci SAJAGAT, aturan terkunci SAJAGAT yang berlaku. Bahasa balasan dan bahasa dialog mengikuti pengguna/pemilik proyek, bukan default bawaan mana pun.

## Purpose
Muse 内置视频（Muse Video）从提示词到成片的完整闭环：写提示词、生成、长片分段拼接、抽帧验证。不做锁脸承诺；需要锁脸的线走 Seedance 第三方。

## Workflow
1. **镜头设计**（可选上游）：复杂镜头先用 `cinematic-shot-design` 做导演风格匹配与镜头决策，其输出的可执行 prompt 直接作为本流程的提示词素材。简单需求跳过。
2. **写提示词**：按 `references/prompt-template.md` 六段式模板写；cinematic-shot-design 的输出按模板字段归位。用户定稿后原样传入 `media.generate_video`，不擅自改写、扩写。用户长期默认项（台湾腔国语对白）见 `references/dialogue.md`，单独标注后附加。
3. **生成**：纯文本优先；要用参考图时，先确认文件存在且文件名为 ASCII（中文文件名上传会被上游 400 拒绝）。能力边界见 `references/model-notes.md`。
4. **长片（>10 秒，默认总长 20–30 秒，见规则 SAJAGAT 11）**：按节拍拆成多段，每段一个独立提示词；后一段用前一段的 `resume_from_snapshot_id` 接续，保证人物场景连贯；最后 ffmpeg 拼接。见 `references/stitch-workflow.md`。
5. **验证**：每段用 `bin/extract_frames.py` 抽帧自查；正式审片用 `ai-director-video-review`（单条/多版本/连续镜头三模式，证据链 + 四级发布结论 + 最小返修）。音频、口型、动态连贯性我看不见听不见，必须明说、交用户终验。
6. **沉淀**：每个实验写一张案例卡进 `references/cases/`（提示词要点、结果、偏差、教训）。

## 相关 Skills
- 上游（生成前）：`cinematic-shot-design` —— 电影镜头设计与导演风格匹配，输出可执行 prompt。
- 下游（生成后）：`ai-director-video-review` —— AI 导演审片：技术完整性、连续性、生成痕迹检查，输出发布结论与返修方案。
- 链路见 `references/integration.md`。

## Output Contract
- 成片视频文件（`workspace/prompt-experiments/<日期>/`）；长片额外交付拼接版，保留分段文件。
- 抽帧自查结论：哪些吃进了提示词、哪些偏了、偏差原因推测。
- 明确列出需用户终验的项（音频、口型、动态细节），不含糊。

## ATURAN TERKUNCI SAJAGAT (mengikat siapa pun yang memakai skill ini — agen maupun pengguna; berlaku untuk video sepanjang apa pun)

1. **Prompt dulu, generate belakangan.** Prompt enam bagian (durasi/rasio — karakter — tempat — alur per detik — kamera — suara/dialog — larangan) selalu ditunjukkan kepada pengguna dan disetujui dulu. Versi yang disetujui dipakai apa adanya untuk generate; agen tidak mengubah, menambah, atau memolesnya diam-diam.
2. **Deskripsi karakter kata-per-kata sama di semua segmen.** Teks deskripsi setiap karakter disalin persis ke prompt setiap segmen, tanpa diubah redaksinya sedikit pun. Mengubah redaksi deskripsi adalah penyebab utama wajah berubah antar-segmen.
3. **Kontinuitas metode gabungan (frame-akhir + snapshot).** Segmen berikutnya selalu diberi DUA kunci sekaligus: (a) frame terakhir segmen sebelumnya — diekstrak dengan `ffmpeg -sseof -0.3 -i segN.mp4 -vframes 1 segN_last.png` — sebagai gambar input, dan (b) `resume_from_snapshot_id` dari segmen sebelumnya. Setiap segmen ditutup dengan pose akhir yang jelas, stabil, dan menghadap kamera; prompt segmen berikutnya memerintahkan untuk mulai persis dari pose/gambar itu (posisi, pakaian, tempat, cahaya sama).
4. **Tanpa musik — default terkunci.** Tidak ada musik, lagu, atau instrumen dalam bentuk apa pun di segmen mana pun, kecuali pengguna secara jelas meminta musik. Alasannya: musik yang dibuat per-segmen selalu berbeda dan terdengar canggung di sambungan. Segmen tanpa dialog hanya berisi suara suasana alami yang pelan dan konsisten dengan lokasi; segmen dialog hanya berisi dialog yang jelas ditambah suara suasana yang sangat pelan. Larangan musik ditulis di bagian Suara DAN di daftar Larangan pada setiap prompt.
5. **Sambungan selalu crossfade, bukan potong langsung.** Penggabungan akhir memakai ffmpeg `xfade` transisi `fade` 0,6 detik di setiap sambungan, dengan `acrossfade` audio berdurasi sama. Durasi total menyusut sebesar total tumpang-tindih fade — itu normal. Kualitas fade ditentukan oleh kecocokan pose di titik sambung, bukan oleh jenis efeknya: jika pose di satu sambungan meleset dan muncul bayangan dobel (ghosting) pada frame tengah transisi, pendekkan fade pada sambungan itu saja menjadi 0,3 detik — jangan mengganti jenis transisi (transisi dissolve terbukti lebih jelek: muncul bintik grain). Contoh perintah ada di `references/stitch-workflow.md`.
6. **Cek frame wajib.** Setiap segmen diekstrak frame-nya (`bin/extract_frames.py`) dan diperiksa sebelum lanjut ke segmen berikutnya; video final diperiksa di setiap titik sambungan (±0,5 detik) dan di setiap titik alur penting. Hasilnya dilaporkan dengan jujur: apa yang sesuai prompt, apa yang meleset, termasuk ghosting pada transisi. Video yang frame-nya belum diperiksa tidak boleh dinyatakan "tidak ada masalah".
7. **Blind spot dinyatakan, tidak pernah diklaim beres.** Agen tidak bisa mendengar audio dan tidak bisa menonton gerakan video. Karena itu audio, lip-sync (kesesuaian gerak bibir dengan dialog), ketiadaan musik, dan kelancaran gerakan selalu dicantumkan sebagai item cek-final pengguna. Agen hanya boleh melaporkan bukti dari frame diam (misalnya mulut terbuka/tertutup pada satu titik waktu), bukan kesimpulan tentang gerakan.
8. **Pengiriman file + hash yang terbaca.** File final dikirim sebagai lampiran dari folder file milik pengguna (bukan dari folder kerja/eksperimen — lampiran dari folder eksperimen pernah gagal dengan pesan "video not found"), dan selalu disertai: nama file, ukuran dalam byte, durasi, hash SHA-256, dan hash MD5. File per-segmen tetap disimpan di folder proyek.
9. **Format portrait untuk TikTok.** Format default semua video adalah portrait 9:16 dan dinyatakan secara eksplisit di baris pertama setiap prompt, kecuali pengguna meminta rasio lain. (Skill dasar sudah mengenal penyebutan rasio di prompt — SAJAGAT menguncinya ke portrait sebagai default TikTok.) Catatan terukur: model kadang mengabaikan rasio yang diminta dan mengeluarkan rasio portrait lain (misalnya ±3:4) — selama konsisten antar-segmen, hasil itu diterima apa adanya; pemotongan (crop) ke 9:16 hanya dilakukan atas permintaan pengguna.
10. **Disiplin bibir untuk adegan banyak karakter (dialog).** Agar karakter yang tidak sedang berbicara tidak ikut menggerakkan bibir:
    - **Satu segmen = satu pembicara.** Giliran bicara dibagi per segmen; jangan menaruh dua pembicara bergantian dalam satu segmen jika bisa dihindari. Karakter tanpa foto referensi boleh lahir dari teks di segmen pertamanya, lalu dikunci ke segmen-segmen berikutnya dengan metode aturan 3.
    - **Blok ATURAN BIBIR wajib** ditulis sebagai bagian tersendiri di setiap prompt segmen dialog, menyebut pembicara dan pendiam dengan nama/deskripsi karakternya secara eksplisit, dengan bunyi baku: "Hanya [pembicara] yang mulutnya bergerak berbicara. Mulut [karakter lain] TERTUTUP RAPAT dari awal sampai akhir segmen: tidak membuka mulut, tidak bergumam, tidak ikut berbicara, tidak menggerakkan bibir sama sekali. [Karakter lain] hanya boleh tersenyum dengan bibir tertutup, mengangguk pelan, dan berkedip."
    - **Ulangi di daftar Larangan**: "jangan mulut [karakter lain] bergerak atau terbuka; jangan [karakter lain] ikut berbicara."
    - Dialog setiap karakter ditulis persis (kalimat, bahasa, nada) di segmennya sendiri, dan hanya di segmen itu.
    - Bukti frame hanya menunjukkan mulut terbuka/tertutup pada titik sampel; penilaian akhir gerak bibir tetap cek-final pengguna (aturan 7).

11. **Durasi bawaan 20–30 detik — hemat kuota generator.** Paket ini
    memakai generator video Muse, jadi setiap detik segmen memakan
    limit generate harian. Bila pengguna tidak menyebut durasi,
    target totalnya **30 detik maksimal** (2–3 segmen × ±10 detik),
    atau **20 detik** (2 segmen) untuk cerita ringkas — cukup untuk
    hook + isi + penutup/CTA. Jangan membuat bawaan 60 detik/1 menit
    (6 segmen) karena itu membakar kuota dua kali lipat. Video lebih
    panjang dari 30 detik HANYA bila pengguna secara eksplisit
    memintanya; bila pengguna minta durasi tertentu, ikuti durasi itu.

## Operating Rules
1. 所有回复用简体中文。(Catatan SAJAGAT: aturan bahasa asli penulis dasar — untuk pemakaian SAJAGAT, bahasa balasan mengikuti bahasa pengguna, lihat catatan di judul.)
2. 提示词以用户定稿为准；我写的版本先给用户看，确认后再跑。
3. 不承诺人物锁脸、不保证参考图一定像——这是模型能力边界（见 `references/consistency.md`），动手前先说。
4. 单条 10 秒是硬上限；用户要更长，主动给分段拼接方案，不只丢一条 10 秒。
5. 参考图只传 ASCII 文件名；`/tmp` 是临时的，传图前先确认文件存在。
6. 每次生成后必须抽帧看过再交付；没看过的片子不说"没问题"。
7. 任何情况下不编造画面/声音细节——没验过的就说没验过。
