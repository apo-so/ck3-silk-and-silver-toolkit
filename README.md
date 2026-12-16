# 丝绸与白银研学工具包

[Steam 创意工坊 · 丝绸与白银研学工具包](https://steamcommunity.com/sharedfiles/filedetails/?id=3857110316) · [配套交互式玩家手册](https://steamcommunity.com/sharedfiles/filedetails/?id=3857110324)

[功能验收与对照图](verification/README.md) · [兼容性与已知限制](verification/README.md#兼容性与已知限制) · [构建与发布校验](verification/build.md)

[下载 1.0.0 · CK3 1.21.2 安装包](https://github.com/apo-so/ck3-silk-and-silver-toolkit/releases/download/v1.0.0-ck3-1.21.2-player/ck3-silk-and-silver-toolkit-v1.0.0-ck3-1.21.2-player.zip) · [打开交互式手册](https://37pw2uiiomfdx9dqqie.traesite.cn/) · [手册工程](https://github.com/apo-so/ck3-silk-and-silver-handbook)

![威尼斯城堡与地产建设](docs/gallery/01_地产建设_威尼斯城堡.jpg)

《丝绸与白银》更新后，我想知道先升城堡和先补货究竟有什么区别。这个工具包把五类操作放在同一个窗口里，方便从同一个存档分别尝试，再回到游戏里比较结果。

## 1.0.0 · CK3 1.21.2

按类别补货时跳过目的地已有盈余的商品。开罗实测中，铁进口增加 30，琥珀仍缺 20。撤回委托不会保证市场中每个数字都恢复原值。

[本次下载](https://github.com/apo-so/ck3-silk-and-silver-toolkit/releases/tag/v1.0.0-ck3-1.21.2-player) · [原 1.0.0 下载](https://github.com/apo-so/ck3-silk-and-silver-toolkit/releases/tag/v1.0.0)

## 安装与打开

面向《十字军之王 III》1.21.2，简体中文。解压上方安装包，将 `ssyx_yanxue` 和同级的 `ssyx_yanxue.mod` 一起放入 CK3 用户文档目录的 `mod` 文件夹。在启动器中加入播放集并启用。避免与同一作品的其他副本重复加载。

**请先另存一份。** 进入游戏，依次打开「决议」→「重要决议」→「丝绸与白银研学工具包」→「打开研学窗口」。不需要安装手册。

| 分页 | 可以怎样试 |
| --- | --- |
| 地产建设 | 先点等级比较效果，再升降级。改建主楼、建设空地产、增加普通区划容量或拆区前，核对所有者与区内建筑。 |
| 庄园建设 | 从自己的住所开始，区分室内和室外空位。游戏按对应范围选位。 |
| 市场供需 | 查短缺、调入一种货物或处理多种短缺。撤回会撤掉本人用工具包在当前市场发出的委托。 |
| 商会管理 | 预览、速切宗旨，直接体验三项商人声誉决议。 |
| 共和国 | 对照现行法与议会原案。提前结算尚未完成实机验证。 |

能看到的内容取决于启用的游戏内容及角色身份。与其他改动相同建筑、商路或法律的模组一起使用前，请先在存档副本上测试。

## 工程与构建

- [Mod 源码](mod/ssyx_yanxue) 和 [启动器描述](mod/ssyx_yanxue.mod) 共同组成安装包。决议在 `common/decisions`，窗口在 `gui`，交互逻辑在 `common/scripted_guis` 和 `common/scripted_effects`，简中在 `localization/simp_chinese`。
- [工坊介绍](docs/workshop/工坊介绍_BBCode.txt) · [展示图](docs/gallery) · [封面](art/cover.png) · [版本说明](CHANGELOG.md)
- 在仓库根目录运行 `python build.py --verify`。构建器只使用 Python 标准库，读取 `mod/`，按 `release.json` 记录的顺序和属性输出安装 ZIP，逐项读回，并对照发版摘要。
- 修改后运行 `python build.py --out dist-dev`，指定一个新目录。1.0.0 使用 CPython 3.13.3 构建。不同压缩库版本可能影响 ZIP 摘要。GitHub 自动生成的源码包需先构建，直接游玩请用上方安装包。

作者 [apo-so](https://github.com/apo-so) · [素材说明](NOTICE.md)
