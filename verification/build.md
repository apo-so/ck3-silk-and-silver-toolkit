# 构建与发布校验

**源代码**　[v1.0.0 · 3dfdb43ce0b6](https://github.com/apo-so/ck3-silk-and-silver-toolkit/tree/v1.0.0)　·　[下载页](https://github.com/apo-so/ck3-silk-and-silver-toolkit/releases/tag/v1.0.0)　·　[源文件和成品 SHA-256](build.json)

从 v1.0.0 的独立副本在 Windows 上运行 Python 3.13.3。构建器将压缩包内的路径和解压内容逐项对照，再计算完整成品的 SHA-256。本次重建的 1 个成品都与发布清单和 GitHub 给出的整件摘要相符。验收材料在 main 分支维护，发布标签保持原提交。

| 附件 | 字节数 | 重建摘要 | 发布时下载比对 |
|---|---:|---|---|
| [SHA256SUMS.txt](https://github.com/apo-so/ck3-silk-and-silver-toolkit/releases/download/v1.0.0/SHA256SUMS.txt) | 105 | 附带文件 | 完整 |
| [ck3-silk-and-silver-toolkit-v1.0.0.zip](https://github.com/apo-so/ck3-silk-and-silver-toolkit/releases/download/v1.0.0/ck3-silk-and-silver-toolkit-v1.0.0.zip) | 329,959 | 一致 | 完整 |

“重建摘要”对照本地源码生成的文件和远端摘要。“下载比对”单独列出发布当天实际取回并比对过的内容。

在仓库根目录运行以下两条命令。

~~~sh
python build.py --verify --out dist-check
python verification/check.py dist-check
~~~

使用未创建或空的输出目录。不同 Python 或压缩库可能改变 ZIP 的字节结果。直接运行 `python verification/check.py` 可检查公开记录、截图和版本源文件。它只做本地完整性检查，不启动游戏或重演浏览器操作。手动复现实测请看[验收报告](README.md)。
