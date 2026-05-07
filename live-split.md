# 直播录像拼接点识别与切割 Skill

对直播录像 TS 文件进行拼接点检测，自动识别各段边界，并按段切割为独立 MP4 文件。

## 触发条件

- `/live-split <文件路径>`
- "帮我切割这个直播录像"
- "分析一下这个 ts 文件的分割点"
- "把这个视频按拼接点切开"
- "识别一下这个直播录像的断点"

---

## 前置检查

确认 ffmpeg / ffprobe 可用：
```bash
which ffmpeg ffprobe
```
若不可用，提示用户安装：`brew install ffmpeg`（macOS）或 `apt install ffmpeg`（Linux）。

---

## 步骤 1：获取基本信息

```bash
ffprobe -v info -i "INPUT_FILE" 2>&1 | tail -10
```

提取并展示：
- 总时长（秒 / 分钟）
- 视频编码、分辨率、帧率
- 音频编码、采样率
- 文件大小

---

## 步骤 2：场景变化检测

用 ffmpeg `scdet` 滤镜对每一帧计算场景变化分数，写入临时文件。

```bash
# HASH 取文件名 md5 前8位，避免并发冲突
HASH=$(echo "INPUT_FILE" | md5sum | cut -c1-8)
SCORES_FILE="/tmp/scene_scores_${HASH}.txt"

ffmpeg -i "INPUT_FILE" \
  -vf "scdet=threshold=10,metadata=print:file=${SCORES_FILE}" \
  -f null - 2>/dev/null

echo "Done: $(wc -l < ${SCORES_FILE}) lines"
```

> 对于 500MB 左右的文件，此步骤约需 3–5 分钟，请耐心等待。

---

## 步骤 3：分析分割点

用以下 Python 脚本解析场景分数，自动识别拼接点：

```python
import re, statistics

SCORES_FILE = "/tmp/scene_scores_HASH.txt"  # 替换 HASH

# 1. 解析所有帧的场景分数
frames = []
current_pts = None
with open(SCORES_FILE) as f:
    for line in f:
        line = line.strip()
        m = re.match(r'frame:\d+\s+pts:\d+\s+pts_time:(\S+)', line)
        if m:
            current_pts = float(m.group(1))
        elif line.startswith('lavfi.scd.score=') and current_pts is not None:
            score = float(line.split('=')[1])
            frames.append((current_pts, score))

total_dur = frames[-1][0] if frames else 0
print(f"总帧数: {len(frames)}, 总时长: {total_dur:.1f}s ({total_dur/60:.2f}min)")
print(f"最高分: {max(s for _,s in frames):.2f}, 均值: {statistics.mean(s for _,s in frames):.3f}")

# 2. 找高分事件（score > 7），合并 15s 内的相邻帧
high = [(pts, s) for pts, s in frames if s > 7]
high.sort(key=lambda x: x[0])

events = []
prev_pts = None
for pts, s in high:
    if prev_pts is None or pts - prev_pts > 15:
        events.append([pts, s])
    elif s > events[-1][1]:
        events[-1] = [pts, s]
    prev_pts = pts

print(f"\n高分事件数（score>7，合并15s内）: {len(events)}")

# 3. 计算事件间隔，找主要周期
if len(events) >= 2:
    intervals = [events[i+1][0] - events[i][0] for i in range(len(events)-1)]
    # 将间隔 round 到最近的 30s，统计众数
    rounded = [round(iv / 30) * 30 for iv in intervals]
    from collections import Counter
    period_counts = Counter(rounded)
    dominant_period = period_counts.most_common(1)[0][0]
    print(f"主要段落周期: {dominant_period}s ({dominant_period/60:.1f}min)")
    print(f"间隔分布: {dict(period_counts.most_common(5))}")

# 4. 输出所有拼接点
print(f"\n{'#':<4} {'时间':<14} {'分数':<8} {'距上一点'}")
print("-" * 45)
prev = None
for i, (pts, s) in enumerate(events, 1):
    m = int(pts)//60; sec = pts%60
    gap = f"+{pts-prev:.0f}s" if prev else "—"
    print(f"{i:<4} {m:02d}:{sec:05.2f}       {s:<8.2f} {gap}")
    prev = pts

# 5. 输出段落列表
print(f"\n段落预览（共 {len(events)+1} 段）:")
boundaries = [0] + [pts for pts, _ in events] + [total_dur]
for i in range(len(boundaries)-1):
    start, end = boundaries[i], boundaries[i+1]
    dur = end - start
    ms, ss = int(start)//60, start%60
    print(f"  segment_{i+1:02d}: {ms:02d}:{ss:05.2f} ~ {dur:.0f}s ({dur/60:.1f}min)")
```

---

## 步骤 4：展示结果，询问是否切割

将步骤 3 的输出整理后展示给用户，包括：
- 检测到的拼接点数量和时间列表
- 段落数量和每段时长
- 输出目录路径（`{INPUT文件所在目录}/{文件名去扩展名}_segments/`）

**询问用户：** "是否按以上分割点切割？"

若用户确认，继续步骤 5；若用户要求调整（如合并某些段、忽略某个点），按用户意见修改 boundaries 后再切割。

---

## 步骤 5：切割

```python
import subprocess, os

INPUT = "INPUT_FILE"
OUTDIR = os.path.join(os.path.dirname(INPUT),
                      os.path.splitext(os.path.basename(INPUT))[0] + "_segments")
os.makedirs(OUTDIR, exist_ok=True)

# boundaries = [0, splice1, splice2, ..., total_dur]  # 从步骤3获取
boundaries = [...]  # 填入实际值

for i in range(len(boundaries) - 1):
    start = boundaries[i]
    end = boundaries[i + 1]
    seg = i + 1
    outfile = os.path.join(OUTDIR, f"segment_{seg:02d}.mp4")

    cmd = ["ffmpeg", "-y", "-ss", str(start), "-i", INPUT]
    if end is not None and end < float('inf'):
        cmd += ["-t", str(end - start)]
    cmd += [
        "-c:v", "copy", "-c:a", "copy",
        "-movflags", "+faststart",
        "-avoid_negative_ts", "make_zero",
        outfile
    ]

    result = subprocess.run(cmd, capture_output=True)
    if result.returncode != 0:
        print(f"ERROR seg {seg:02d}: {result.stderr[-200:].decode(errors='replace')}")
    else:
        size = os.path.getsize(outfile)
        print(f"segment_{seg:02d}.mp4  {size//1024//1024}MB  OK")

print(f"\n输出目录: {OUTDIR}")
```

> 使用 `-c copy` 流复制，无需重新编码，速度快且画质无损。

---

## 步骤 6：验证

```python
import subprocess, json, os

OUTDIR = "..."  # 填入实际输出目录

total_dur = 0
for i in range(1, 999):
    f = os.path.join(OUTDIR, f"segment_{i:02d}.mp4")
    if not os.path.exists(f):
        break
    r = subprocess.run(
        ["ffprobe", "-v", "quiet", "-print_format", "json", "-show_format", f],
        capture_output=True
    )
    d = json.loads(r.stdout)
    dur = float(d["format"]["duration"])
    size = os.path.getsize(f) // 1024 // 1024
    total_dur += dur
    m, s = int(dur)//60, dur%60
    print(f"segment_{i:02d}.mp4  {m:02d}:{s:04.1f}  {size}MB")

print(f"\n合计: {total_dur/60:.1f} min")
```

---

## 技术原理

直播平台录像通常由多个推流片段拼接而成。拼接工具会重写时间戳、统一 SPS/PPS 参数、平滑码率，导致流层面（PCR、连续性计数器）无法检测到断点。

唯一可靠的检测方式是**视觉内容突变**：`scdet` 滤镜计算相邻帧的像素差异（MAFD），拼接点处画面跳变，分数显著高于正常镜头切换（均值通常 < 1，拼接点 > 7）。

拼接点往往呈等间距分布（如每 5 分钟、每 8 分钟），这是直播平台推流分片机制决定的。

---

## 注意事项

- **场景检测耗时**：步骤 2 需要解码全部视频帧，500MB 文件约 3–5 分钟
- **阈值调整**：若漏检（分割点太少），可将 score 阈值从 7 降到 5；若误检（分割点太多），可提高到 10
- **非等间距文件**：部分录像段落长度不规律，步骤 3 的周期检测仅供参考，以实际高分事件为准
- **临时文件**：场景分数文件写入 `/tmp/`，分析完成后可手动删除
- **输出格式**：固定输出 MP4（H.264 + AAC），与主流播放器兼容；若需其他格式可修改步骤 5 的输出文件名和编码参数
