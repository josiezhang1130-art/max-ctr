# max-ctr

把视频素材、已批准截图或 generated editorial visual 做成高 CTR、可发布、可回填的封面系统。

这不是“套一个封面模板”。它先锁定标题角色与 visual truth，再处理 16:9 / 4:3 / 3:4 的 composition family，最后检查用户实际看到的像素——不拿文件名、版本号或 attachment token 冒充验收。

## 四个硬判断

1. **封面标题与发布标题分开**：`cover_title` 赢点击，`publish_title` 赢搜索与推荐，不能互抄。
2. **真实身份不能被生成图重建**：真人脸、衣着、体型和建筑以 source frame 为真值。
3. **3:4 是 native composition**：不把横版简单 center-crop，也不压扁 typography 去硬塞安全区。
4. **最终像素才是真值**：gallery、voting view、publishing record 都要指向同一个 `final_cover`，并视觉回读。

## 包含什么

```text
SKILL.md                         主工作流与不可妥协项
references/cover-system.md       标题契约、比例系统、CTR 与回填 QA
assets/                          16:9→4:3、9:16→3:4 safe-zone overlays
scripts/extract-frame-window.sh  按时间窗口抽取相邻候选帧
agents/openai.yaml               Codex UI metadata
```

## 安装

列出 Skill：

```bash
DISABLE_TELEMETRY=1 npx --yes skills@latest add \
  https://github.com/josiezhang1130-art/max-ctr.git \
  --list
```

安装到 Codex 和 Claude Code：

```bash
DISABLE_TELEMETRY=1 npx --yes skills@latest add \
  https://github.com/josiezhang1130-art/max-ctr.git \
  --skill max-ctr \
  --agent codex \
  --agent claude-code \
  --global \
  --copy \
  --yes
```

Source-footage mode 的逐帧抽取脚本依赖 `ffmpeg`；其他模式不需要它。

## 关于

作者：Josie Zhang（[@josiezhang1130-art](https://github.com/josiezhang1130-art)），UX → AX designer，12 年经验，现居蒙特利尔。

MIT License。
