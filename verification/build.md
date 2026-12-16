# 1.0.0 · 工坊首发版构建核对

[源码](https://github.com/apo-so/ck3-silk-and-silver-toolkit/tree/v1.0.0-ck3-1.21.2-player) · [下载页](https://github.com/apo-so/ck3-silk-and-silver-toolkit/releases/tag/v1.0.0-ck3-1.21.2-player) · [逐文件清单](build.json)

从仓库根目录运行以下命令。使用全新的输出目录。

~~~sh
python build.py --out dist-check --verify
python verification/check.py dist-check
~~~

下表对应 GitHub 附件。Steam 分发的目录另带条目编号及封面。

| 附件 | 字节 | SHA-256 |
|---|---:|---|
| ck3-silk-and-silver-toolkit-v1.0.0-ck3-1.21.2-player.zip | 330052 | 989d18f7a3ae52be4ba9af4ec2aa4259bc6f3ce6328e0952ef98b55482ccd5ac |
| SHA256SUMS.txt | 123 | dafbd6dd15d4168b7ef3bec27cf94e1e5d0c4f3e7feda7e271303518598eb2b7 |
