# 项目工作入口

## 当前状态
- 当前正文状态：0 章。骨架、总设定、世界规则、五张人物卡、风格卡、六卷大纲、前五章规划已完成。
- 当前最优先任务：写 ch_0001《井底的剑》初稿。
- 当前母设定收束方向：卷一"活下来并拿到引气资格"，主线只推进到"宗门制度压力"，不提前揭天倾。

## 从这里往哪走

### 要继续写正文
1. `workflow/outline-next-chapters.md`（前五章任务书）
2. `workflow/chapter-progress.md`
3. `chapters/drafts/`
4. 必要时回查 `settings/`

### 要修设定
1. `settings/core/core-premise.md`（上位真相 / 红线）
2. `settings/world/cultivation-system.md`（境界与势力）
3. `settings/subsettings/`（人物卡、伏笔账本、风格卡）
4. `workflow/volume-plan.md`

### 要快速回忆摘要
1. `nav/outline.md`
2. `nav/characters.md`
3. `nav/timeline.md`
4. `nav/foreshadowing.md`

## 每次开工的固定动作
```bash
cd /workspace/.trae/skills/novel-studio
python3 scripts/ns_session.py status /workspace/novels/三百年后我回来了
python3 scripts/chapter_startup.py /workspace/novels/三百年后我回来了 ch_0001
```
