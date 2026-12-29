# NekoMote Assets

NekoMote 动态壁纸引擎的资产包。包含角色模型、背景图片与 UI 图标，供 [NekoMote](https://github.com/Chocola-X/NekoMote) 加载使用。

> [!NOTE]
> **资产版本兼容性与下载说明**
>
> **当前工作树使用 version 2 交互会话，需要支持具名触摸区域的 NekoMote。** 本次迁移保留原有静止姿态椭圆坐标、重叠优先级、动作与语音绑定。头、眼和脸跟随脸部轮廓，胸部及下身分别跟随各自的衣物或身体图层。旧版播放器请使用迁移前的资产版本。
>
> 资产库与 NekoMote 引擎独立发布，`v0.7.1`后无需保持版本号同步。每个资产版本兼容对应版本及后续版本的引擎，直到发布新的资产版本。
>
> 例如，资产库 `1.0.0` 可用于引擎 `1.0.0`、`1.2.3`、`1.4.0`、`1.6.8` 等版本；当资产库更新至 `1.8.0` 时，引擎 `1.8.0` 及后续版本均需使用 `1.8.0` 或更新的资产包。
>
> **资产下载：**
>
> 请下载 Releases 中的 **`tar.gz` 源码包**，不要下载 `zip` 源码包！
>
> 资产库使用符号链接（软链接）复用音频文件以节省空间，而 GitHub Releases 自动生成的 ZIP 源码包无法正确保留符号链接，使用该压缩包解压后的资产会导致 NekoMote 启动失败。

## 内容

- **角色模型** — 8 个角色组，每组含多个型号变体
- **背景** — 静态 PNG 背景与分时段动态背景（白天/黄昏/夜晚三相）
- **图标** — UI 控制面板图标

## 目录结构

```
assets/
├── characters/
│   ├── characters.json               # 角色显示名字典
│   └── <角色组>/                     # 如 chocola、azuki、fraise …
│       ├── audio/                    # 角色共享的无损 FLAC 语音
│       │   ├── main/                 # 正常角色语音
│       │   └── little/               # 小猫语音（若有）
│       └── <变体>/                   # 如 date-a、maid-a
│           ├── model.nkm             # schema 6，MessagePack + zlib 压缩容器
│           ├── session.nks.json      # 反应会话（视线/触摸/动作）
│           ├── audio -> ../audio/main # 或 ../audio/little，相对软链接
│           ├── meta.json             # 可选：显示名、排序、裁切等
│           └── textures/             # PNG 纹理图集
├── backgrounds/
│   ├── background.json               # 静态背景显示名字典
│   ├── BG_*.png                      # 静态背景
│   └── dynamic/
│       ├── background.json           # 动态背景显示名字典
│       └── <组名>/                   # 如 BG_01
│           ├── config.json           # 各相图片与切换时间
│           ├── A.png                 # 白天相
│           ├── B.png                 # 黄昏相
│           └── C.png                 # 夜晚相
└── icons/
    └── toggle.png                    # UI 面板图标
```

> 资产根目录下的 `config.json`（壁纸运行配置）不包含在本仓库中，它由 NekoMote 首次运行时自动生成。背景分组内的 `config.json` 属于资产，应当保留。

PNG 只优化编码和移除不参与运行时解码的元数据，解码后的 RGBA 像素不变。模型、会话、
音频、角色与背景的多语言名称均应保留；更新资产时不要用旧名称字典覆盖当前版本。
复制或打包时保留软链接，并整体移动 `assets/`，相对链接即可继续使用。

## 使用方法

### 配合播放器

将本仓库内容放入 NekoMote 的 `assets/` 目录，然后启动播放器：

```bash
nekomote_player --assets /path/to/assets --character chocola/date-a
```

### 配合 Plasma 壁纸

安装 NekoMote Plasma 插件后，在壁纸配置中将 assets 目录指向本仓库的路径即可。

### 角色名格式

角色名采用 `组/变体` 格式，例如 `chocola/date-a`、`fraise/maid-a`。完整列表见 `characters/characters.json`。

## 资产来源

- **角色模型与背景图片** — 原始素材来自 NEKOPARA Steam 版游戏，使用 [FreeMote](https://github.com/UlyssesWu/FreeMote) 工具解包，再经 NekoMote 资产导入器（`nekomote_import`）规范化为引擎格式（schema 6 模型 `model.nkm`）。
- **动作反应会话**（`session.nks.json`，含视线/触摸/动作）— 由本仓库维护者自行配置，非游戏原始数据。

如需从原始素材重新生成模型与背景，参见 [NekoMote 主仓库](https://github.com/Chocola-X/NekoMote) 的「资产准备」章节。

## 许可证

本仓库采用 [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/) 协议，见 [LICENSE](LICENSE)。

即：允许以非商业目的使用、修改与分发，但须署名原素材来源，并以相同协议发布衍生作品。许可依据 [FreeMote](https://github.com/UlyssesWu/FreeMote) 使用条款。
