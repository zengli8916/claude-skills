# claude-skills

Claude Code 自定义技能集合，用于日常运营和数据分析场景。

## 技能列表

### live-split — 直播录像拼接点识别与切割

对直播平台导出的 TS 录像文件，自动检测拼接点并切割为独立 MP4 片段。

**适用场景：** 直播录像通常由多个推流片段拼接而成，时间戳被重写后流层面无法检测断点，本技能通过视觉内容突变（`scdet` 滤镜）识别拼接位置。

**触发方式：**
```
/live-split /path/to/recording.ts
```
或直接描述：
```
帮我切割这个直播录像 /path/to/recording.ts
```

**依赖：** `ffmpeg` / `ffprobe`（`brew install ffmpeg`）

**输出：** 与输入文件同目录下的 `{filename}_segments/` 文件夹，包含按序编号的 MP4 文件。

## 安装

将技能文件复制到 Claude Code 技能目录：

```bash
cp live-split.md ~/.claude/skills/
```

## 技术原理

直播平台录像拼接后，PCR、连续性计数器、SPS/PPS 均被重写，流层面无断点痕迹。唯一可靠的检测方式是视觉内容突变：`scdet` 滤镜计算相邻帧像素差异（MAFD），拼接点处分数显著高于正常镜头切换（均值 < 1，拼接点通常 > 7），且呈等间距分布（由平台推流分片机制决定）。
