# ClashVerge-rules

- 上游快照放在 `sources/qx/`，保留 `sources/upstream.lock.json` 的提交与校验记录。不要在整理目录时顺带刷新上游。
- 从 `tools/` 维护生成逻辑，保留 `rules/` 订阅路径及 `examples/` 示例引用。只使用脱敏配置。
- 在根目录运行 `python3 tools/build.py --check` 和 `python3 -m unittest discover -s tools -p "test_*.py"`。差异先查来源，避免直接编辑生成结果。
