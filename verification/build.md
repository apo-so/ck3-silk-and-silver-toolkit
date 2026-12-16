# 1.0.0 · CK3 1.21.2 构建与核对

[版本源文件](https://github.com/apo-so/ck3-silk-and-silver-toolkit/tree/v1.0.0-ck3-1.21.2) · [下载件](https://github.com/apo-so/ck3-silk-and-silver-toolkit/releases/tag/v1.0.0-ck3-1.21.2) · [构建输入和附件清单](build.json)

从干净目录使用 CPython 3.13.3 重建，逐个核对 ZIP 内文件与完整附件摘要。可将下载文件的 SHA-256 与下表、发布页或 [SHA256SUMS.txt](../SHA256SUMS.txt) 比较。清单自身不计入清单。

| 附件 | 字节 | SHA-256 |
|---|---:|---|
| [ck3-silk-and-silver-toolkit-v1.0.0-ck3-1.21.2.zip](https://github.com/apo-so/ck3-silk-and-silver-toolkit/releases/download/v1.0.0-ck3-1.21.2/ck3-silk-and-silver-toolkit-v1.0.0-ck3-1.21.2.zip) | 330052 | 989d18f7a3ae52be4ba9af4ec2aa4259bc6f3ce6328e0952ef98b55482ccd5ac |
| [SHA256SUMS.txt](https://github.com/apo-so/ck3-silk-and-silver-toolkit/releases/download/v1.0.0-ck3-1.21.2/SHA256SUMS.txt) | 116 | ad3461182b607ea65a6a5ed63642b60244b67a91ad3a01124f9aeec0c925d2a0 |

在仓库根目录运行以下命令，使用全新的输出目录。

~~~sh
python build.py --verify --out dist-check
python verification/check.py dist-check
~~~

核验脚本检查源文件、验收材料和指定的构建产物。它不执行游戏或浏览器。复测方法见[验收报告](README.md)。
