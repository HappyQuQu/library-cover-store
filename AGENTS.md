# Library Cover Store 项目规则

- 模板目录规范、分类和发布流程以 [README](README.md) 为准。更新模板时同步 `GALLERY.md` 的预览、尺寸、版本和链接；数量变化时同步 README。
- 用 `python3 scripts/publish.py check` 和 `python3 -m unittest discover -s tests -v` 验证。需要检查 ZIP 时用 `python3 scripts/publish.py build`，并在应用中导入单套 ZIP 检查实际预览。
- 发布产物由脚本生成到 `.store-build/`；模板数据和预览图在各自模板目录维护。
