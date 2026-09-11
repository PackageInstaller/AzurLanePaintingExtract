# AzurLanePaintingExtract

碧蓝航线立绘还原 CLI

## 安装依赖

- Python 3.9+
- `pip install UnityPy Pillow numpy requests rich`
- [luajit-decompiler](https://github.com/PackageInstaller/luajit-decompiler)（Arch 下可用 AUR 包 `luajit-decompiler-git`）

## 用法

```bash
python3 cli.py --help
```

### 批量还原

```bash
python3 cli.py batch --jobs 16
python3 cli.py batch --jobs 16 --full
python3 cli.py batch --jobs 16 --only kaiersheng,xiangbin_h   # 只转换指定 key
python3 cli.py batch --jobs 16 --no-expr                       # 不导出表情差分, 快速测试
```

参数：

- `--full`：忽略增量状态，强制重转全部立绘
- `--only KEY[,KEY]`：只转换指定立绘 key（调试单个皮肤用）
- `--no-expr`：只写主图，不导出 `..._表情N.png` 差分
- `--hx` / `--n`：额外导出 `_hx` 和谐立绘 / `_n` 局部背景立绘

### 单张还原

```bash
python3 cli.py restore Assets/painting/xxx_tex [--bust] [--out out.png]
```

## 立绘拼合规则

`Assets/painting/<key>` prefab 是游戏实例化的立绘：

- 画布 = **key 层画布 ∪ 全部 layers 子层 box**。Unity 的 RectTransform 不裁剪
  mesh，子层超出 key 画布的部分（如 `kaiersheng_jz` 的左右两侧）也会绘制
- key 层画布 = 有 `mMesh` 时用 `mRawSpriteSize`，纯 Sprite（`mMesh=0`）时用
  `Sprite.m_Rect`（此时 prefab 里的 `mRawSpriteSize` 可能是过期的旧值）。
- 子层的资源包按 prefab 依赖表（`m_Sprite.m_FileID` → `SerializedFile.externals`
  → 包内 `CAB-xxx`）反查：部分皮肤没有 `<key>_tex`（如 `xiangbin_h` 的底图在
  `xiangbin_h_1_tex`）
