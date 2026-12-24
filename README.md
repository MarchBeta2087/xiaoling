# 小铃

本仓库收录原创角色（OC）“小铃”的人物设定、日记、未来规划与相关人物档案。

- 当前版本：v11.0.0
- 作者：MarchBeta2087
- 版权：© 2026 MarchBeta2087
- 仓库：<https://github.com/MarchBeta2087/xiaoling>
- 合并阅读版：[packaged_file.md](packaged_file.md)
- 当前情况：[current_situation.md](current_situation.md)

## 许可

本仓库采用混合许可：

- 仓库中的 Markdown 文本（包括 `packaged_file.md`）采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可，法律文本见 [LICENSE](LICENSE)。
- [text_packager.py](text_packager.py) 采用 [MIT License](LICENSE-MIT) 许可。
- 本仓库保留所有旧 tag；旧 tag 中的 OC 文本同样适用 CC BY 4.0，可继续查阅和研究。

使用、改编或再分发时，请保留作者署名 `MarchBeta2087`、作品名称、仓库链接和许可证说明，并注明是否作出修改。

## 虚构声明

本仓库中的人物、地点与事件均为虚构，如有雷同，纯属巧合。

## 打包

`packaged_file.md` 由 `text_packager.py` 根据 `meta.json` 自动生成。修改设定文件后，可在仓库根目录运行：

```sh
python text_packager.py
```

脚本依赖 `pytz` 与 `tzlocal`。
