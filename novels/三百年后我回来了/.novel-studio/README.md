# .novel-studio

这是项目的结构化工作内核，存放：
- Model 配置已全局化，不再在项目内保存；使用 `ns_model_config.py global set` 管理
- `state.json`：小说项目状态
- `chapter-meta.json`：章节元数据
- chapter summary
- chapter packet
- `indexes/`：active indexes
- `history/`：创作历史记录，每次创作/润色/修改产生新内容时独立存档
- `outputs/`：直连 API 生成输出
- `logs/`：workflow logs
- clip indexes / Clip 资产索引
