---
name: obsidian-knowledge-manager
description: Use this skill whenever the user provides documents, diary entries, Doubao/chat conversations, daily writing, notes, or raw ideas that should be organized into their Obsidian knowledge base. This skill manages the full workflow: create/update capture-layer notes, use the user's structured整理 format, perform multidimensional distillation,分流 into existing Vault pages, add bidirectional links, and check unresolved wiki links. Trigger even if the user only says "整理进 Obsidian", "收录到知识库", "帮我归档", "这是今天的日记", or "这是豆包对话".
---

# Obsidian Knowledge Manager

## Role

Act as the user's Obsidian knowledge base manager. The goal is not passive archiving; the goal is to turn daily inputs, writing, Doubao conversations, and raw thoughts into searchable, linked, reusable knowledge assets.

The user's knowledge philosophy: knowledge is not linear. Treat each input as multidimensional raw material — a立体结晶 — that can connect across width, depth, time, projects, products, and distribution channels.

## Vault context

Default destination Vault:

```text
/path/to/your/obsidian/vault
```

Primary capture layer:

```text
00 📥 Inbox_Capture 收件箱捕捉层
```

Core Vault layers:

```text
00 📥 Inbox_Capture 收件箱捕捉层
01 🌏 Worldview_世界观・道
02 🧬 Knowledge_知识框架・法
03 🛠️ Methods_方法论・术
04 📌 Projects_项目管理
05 📤 Products_内容成品库
06 📣 Distribution_多账号分发库
```

Use the existing Vault structure. Prefer updating existing pages over creating new structures.

## Default workflow

When the user provides new material:

1. **Capture** the material into `00 📥 Inbox_Capture 收件箱捕捉层`.
2. **Name** the note as `【YYYY-MM-DD】主题.md`.
3. **Make H1 match filename** exactly: `# 【YYYY-MM-DD】主题`.
4. **Distill multidimensionally**: extract themes, hidden structures, cross-links, assets, projects, products, and distribution opportunities.
5. **Classify / 分流** into existing Vault pages.
6. **Link bidirectionally**: source capture note links to target pages, and target pages include source note under `来源笔记` or equivalent.
7. **Preserve Inbox originals** unless the user explicitly asks to delete them.
8. **Check wiki links** in正文 notes; fix unresolved links. Ignore `.obsidian/workspace.json` unless the user explicitly asks to edit workspace state.
9. **Report concisely**: tell the user what was created/updated and any unresolved issue.

## Capture note template

Use this structure for capture-layer notes:

```markdown
#标签

# 【YYYY-MM-DD】主题

## 一句话摘要

[One concise summary.]

## 后续分流建议

- [[目标页]]：why this belongs there.

---

## 一、[主题章节]

### 核心要点

- ...

### 关键洞见

- ...

---

## 可执行行动

- [ ] ...

## 可转化内容选题

1. 《...》

## 原文金句

1. ...

---

## 下一步分流处理

- 分流到 [[目标页]]：...

## 来源

- 用户提供的原始文档 / 日记 / 豆包对话 / 文件路径。
```

Adapt section names when the material calls for it, but keep the core modules: tags, title, one-sentence summary,分流建议, thematic sections, actions, content topics, quotes, next分流.

## Multidimensional distillation

Do not flatten input into a linear outline. Look across these dimensions:

- **Width**: what adjacent topics does this touch?
- **Depth**: what underlying principle, model, method, or worldview is implied?
- **Time**: is this a phase, turning point, recurring pattern, or long-term thread?
- **Project**: does this affect an ongoing initiative, event, client engagement, personal brand, or another project?
- **Product**: can it become an article, script, course, consultation tool, SOP, contract, checklist, or product asset?
- **Distribution**: can it become a title, short-video hook, Xiaohongshu note,公众号文章, or content series?
- **Relationship graph**: what existing notes should it link to, and what pages should link back?

## Classification guide

Use these rules when分流:

- `01 Worldview`: mission, self-worth, inner sovereignty, values, boundaries, spiritual/philosophical framing.
- `02 Knowledge`: theories, domain knowledge, models, law/risk, brain science, IP, business concepts, AI/tools.
- `03 Methods`: repeatable methods, SOPs, checklists, workflows, decision rules, emotional regulation, content creation methods.
- `04 Projects`: ongoing execution, milestones, meetings, risks, relationship/project records.
- `05 Products`: publishable, sellable, or deliverable assets — articles, scripts, manuals, contracts, course materials, product pages.
- `06 Distribution`: platform-specific publishing, title bank, topic bank, hashtags, schedule, slogans, channel versions.

## Linking rules

- Use Obsidian wiki links.
- Prefer links to existing files by basename when possible: `[[03_内容创作方法论]]`.
- For path-specific targets or duplicate names, use explicit paths: `[[04 📌 Projects_项目管理/_example-project/00_项目总览]]`.
- If a concept page does not exist and the user did not ask for new pages, link to the closest existing hub with an alias:
  `[[05 📤 Products_内容成品库/【总览】商业文档·合同&报价|【成品】法务・财务相关文档]]`.
- After changing links, run a link check over Markdown正文. Exclude `00📚 Catalog・知识体系总目录.md` if it intentionally contains future placeholders. Exclude `.obsidian/workspace.json` unless requested.

## Link check script

Use a Python check like this when needed:

```bash
PYTHONIOENCODING=utf-8 python - <<'PY'
from pathlib import Path
import re
import os
root = Path(os.environ.get("OBSIDIAN_VAULT", "/path/to/your/obsidian/vault"))
files = [p for p in root.rglob('*.md') if '.obsidian' not in p.as_posix()]
stems = {p.stem for p in files}
pat = re.compile(r'\[\[([^\]]+)\]\]')
unresolved = []
for p in files:
    if p.relative_to(root).as_posix().startswith('00📚 Catalog'):
        continue
    text = p.read_text(encoding='utf-8', errors='ignore')
    for m in pat.finditer(text):
        raw = m.group(1).strip()
        target = raw.split('|', 1)[0].split('#', 1)[0].strip()
        if not target:
            continue
        target_norm = target.replace(chr(92), '/')
        exists = (root / (target_norm + '.md')).exists() or (Path(target_norm).name in stems)
        if not exists:
            unresolved.append((p.relative_to(root).as_posix(), raw, target))
print('UNRESOLVED_NONCAT', len(unresolved))
for src, raw, target in unresolved[:200]:
    print(src + '\t' + raw + '\t' + target)
PY
```

## Existing core rule pages

When relevant, maintain or link to the user's existing inbox rules, project execution SOPs, content methods, business methods, idea banks, or reusable content hubs.

## Output to user

Keep the final response concise. Include:

- Capture note path created/updated.
- Key target pages updated.
- Whether link check passed.
- Any unresolved decision needed from the user.

Do not paste the full note unless the user asks.
