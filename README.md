# Anthropic Serif SC

一个用于个人设备的中英文字体合成方案。

目标是：**保留 Anthropic Serif Text 的英文观感，同时补入 Noto Serif SC 的中文汉字**。  
最终效果是英文、拉丁数字与标点尽量保持 Anthropic 原样，中文汉字使用 Noto Serif SC 的衬线字形。

> 注意：请自行确认 Anthropic Serif 字体文件的来源与授权。本文档只描述个人设备上的字体合成与安装流程，不建议分发合成后的字体文件。

---

## 效果

### 手机端预览 / 安装方式

第一张图是手机端字体预览与应用方式，使用 **zFonts / zFont** 导入字体。

![手机端字体预览](./images/mobile-zfonts-preview.jpg)

### ChatGPT / Claude 类网页效果

第二张图是网页正文效果。英文显示为 Anthropic Serif 风格，中文为衬线中文。

![网页正文效果](./images/mobile-chat-preview.jpg)

### 手机桌面效果

第三张图是系统桌面效果。英文 App 名有明显 Anthropic Serif 风格，中文文件夹名使用中文衬线字体。

![手机桌面效果](./images/mobile-home-preview.jpg)

---

## 设计思路

最初尝试过两种方案：

1. **以 Noto Serif SC 为基准，导入 Anthropic 英文**
2. **以 Anthropic Serif 为基准，导入 Noto Serif SC 中文**

最终采用第二种。

原因是：以 Noto Serif SC 为基准时，系统 UI 的数字、标点、宽度、字体度量、fallback 行为容易被 Noto 主导，手机端会出现英文异常大、标点样式异常、整体 UI 变样等问题。

最终方案：

```text
Anthropic Serif Text Regular 原样作为基准
只从 Noto Serif SC Regular 导入中文汉字
不替换 Anthropic 的英文、数字、标点、空格、kerning、GPOS / GSUB
```

这样可以最大程度保留 Anthropic Serif 的英文排版，同时让中文不再回退到 MiSans。

---

## 文件准备

需要准备：

```text
AnthropicSerif-Text-Regular-Static.otf
NotoSerifSC-Regular.ttf
```

建议目录：

```text
D:\fonts\merge\
```

目录结构示例：

```text
merge/
├─ AnthropicSerif-Text-Regular-Static.otf
├─ NotoSerifSC-Regular.ttf
└─ merge_cjk.py
```

---

## 字体合成脚本

使用 FontForge 执行。

FontForge 中选择：

```text
File → Execute Script...
Language: Python
```

脚本如下：

```python
import fontforge
import psMat
import os

# 改成你的字体文件所在目录
BASE_DIR = r"D:\fonts\merge"

BASE_FONT = os.path.join(BASE_DIR, "AnthropicSerif-Text-Regular-Static.otf")
CN_FONT = os.path.join(BASE_DIR, "NotoSerifSC-Regular.ttf")

OUTPUT_FONT = os.path.join(BASE_DIR, "AnthropicSerif-Text-Regular-CJK.otf")

# 不改 Anthropic 的 family / metrics / lookup / kerning。
# 只改输出文件名。
RENAME_FONT = False

# 如果需要避免和原 Anthropic 字体冲突，可以改成 True。
NEW_FAMILY_NAME = "Anthropic Serif Text CJK"
NEW_FULL_NAME = "Anthropic Serif Text CJK Regular"
NEW_POSTSCRIPT_NAME = "AnthropicSerifTextCJK-Regular"

# Noto Serif SC 是 1000 UPM，Anthropic 是 2000 UPM。
# 自动按 em 比例缩放：2000 / 1000 = 2.0。
# 中文偏大则改 0.96 / 0.98；中文偏小则改 1.02 / 1.04。
CJK_VISUAL_TWEAK = 1.00

# 只导入汉字，不导入中文标点。
IMPORT_CJK_EXT_A = True          # U+3400 - U+4DBF
IMPORT_CJK_UNIFIED = True        # U+4E00 - U+9FFF
IMPORT_CJK_COMPAT = True         # U+F900 - U+FAFF
IMPORT_IDEOGRAPHIC_ZERO = True   # U+3007：〇，常用中文数字


def require_file(path):
    if not os.path.exists(path):
        raise Exception("File not found: " + path)


def iter_hanzi_codepoints():
    cps = []

    if IMPORT_IDEOGRAPHIC_ZERO:
        cps.append(0x3007)

    if IMPORT_CJK_EXT_A:
        cps.extend(range(0x3400, 0x4DC0))

    if IMPORT_CJK_UNIFIED:
        cps.extend(range(0x4E00, 0xA000))

    if IMPORT_CJK_COMPAT:
        cps.extend(range(0xF900, 0xFB00))

    return cps


def has_glyph(font, cp):
    try:
        slot = font.findEncodingSlot(cp)
        if slot == -1:
            return False

        g = font[cp]
        return g is not None and g.isWorthOutputting()
    except Exception:
        return False


def copy_hanzi_outline(src_font, dst_font, cp, scale):
    if not has_glyph(src_font, cp):
        return False

    # Anthropic 基本不会有汉字；如果真有，跳过，避免改动原 Anthropic 字符。
    if has_glyph(dst_font, cp):
        return False

    src_glyph = src_font[cp]

    # 复制前先解除 Noto 的组件引用，避免组件引用丢失
    try:
        src_glyph.unlinkRef()
    except Exception:
        pass

    dst_glyph = dst_font.createChar(cp, "uni%04X" % cp)
    dst_glyph.clear()

    # 只复制轮廓，不复制 lookup / anchor / kerning / 标点 / 字体表
    dst_glyph.foreground = src_glyph.foreground

    # 缩放到 Anthropic 的 em 坐标系
    dst_glyph.transform(psMat.scale(scale))

    # advance width 同步缩放
    dst_glyph.width = int(round(src_glyph.width * scale))

    # 清掉 glyph 级别的定位信息，避免 Anchor Lost / GPOS 干扰
    try:
        dst_glyph.anchorPoints = ()
    except Exception:
        pass

    try:
        dst_glyph.removePosSub("*")
    except Exception:
        pass

    try:
        dst_glyph.round()
    except Exception:
        pass

    return True


def main():
    require_file(BASE_FONT)
    require_file(CN_FONT)

    # 以 Anthropic 为基准，完整保留 Anthropic 本身
    dst = fontforge.open(BASE_FONT)
    src = fontforge.open(CN_FONT)

    dst.encoding = "UnicodeFull"
    src.encoding = "UnicodeFull"

    print("Base Anthropic font:", BASE_FONT)
    print("Source CJK font:", CN_FONT)
    print("Output:", OUTPUT_FONT)
    print("Anthropic em:", dst.em)
    print("Noto em:", src.em)

    cjk_scale = (float(dst.em) / float(src.em)) * CJK_VISUAL_TWEAK
    print("CJK scale:", cjk_scale)

    imported = 0
    skipped_existing = 0

    for cp in iter_hanzi_codepoints():
        if has_glyph(dst, cp):
            skipped_existing += 1
            continue

        ok = copy_hanzi_outline(src, dst, cp, cjk_scale)

        if ok:
            imported += 1
            if imported % 1000 == 0:
                print("Imported:", imported)

    print("Total imported Hanzi glyphs:", imported)
    print("Skipped existing glyphs:", skipped_existing)

    if RENAME_FONT:
        dst.familyname = NEW_FAMILY_NAME
        dst.fullname = NEW_FULL_NAME
        dst.fontname = NEW_POSTSCRIPT_NAME

    dst.generate(OUTPUT_FONT)

    src.close()
    dst.close()

    print("Generated:", OUTPUT_FONT)


main()
```

输出文件：

```text
AnthropicSerif-Text-Regular-CJK.otf
```

---

## 手机端使用方式

使用 **zFonts / zFont** 导入生成后的字体文件。

大致流程：

```text
1. 将 AnthropicSerif-Text-Regular-CJK.otf 传到手机
2. 打开 zFonts / zFont
3. 选择本地字体文件
4. 进入 Font Preview
5. 确认英文和中文显示正常
6. 按应用内提示生成主题字体或应用字体
7. 应用后重启桌面或重启手机
```

验证文本：

```text
我是个 jdjdjjdjdjgay
GPT / Claude 语音能力的现实边界
ChatGPT 适合语音思考和对话
```

预期效果：

```text
英文：Anthropic Serif Text
中文汉字：Noto Serif SC
数字 / 标点：保留 Anthropic 原样或由系统 fallback 处理
```

---

## Windows 端使用方式

### 1. 安装字体

在 Windows 中双击：

```text
AnthropicSerif-Text-Regular-CJK.otf
```

然后点击：

```text
安装
```

或者右键字体文件：

```text
安装 / 为所有用户安装
```

### 2. 使用 noMeiryoUI 修改系统字体

Windows 全局 UI 字体可以用 **noMeiryoUI** 修改。

推荐方式：

```text
1. 打开 noMeiryoUI
2. 选择要修改的 UI 字体项
3. 指定 AnthropicSerif-Text-Regular-CJK
4. 应用
5. 注销或重启 Windows
```

注意：Windows 全局改成衬线字体后，资源管理器、设置、菜单、部分旧软件的显示可能会变化。更稳的方式是只在浏览器、编辑器或阅读器中指定该字体。

---

## 推荐使用场景

适合：

```text
Claude / ChatGPT 网页阅读
Markdown 阅读
Notion / Obsidian / Markor 文字显示
桌面系统轻度美化
```

不适合：

```text
高密度表格
代码编辑器主字体
金融 / 医疗 / 运维系统界面
需要极强可读性的工作 UI
```

代码字体建议继续使用：

```text
Cascadia Code
JetBrains Mono
Consolas
```

---

## 调整参数

如果中文过大或过小，只调整：

```python
CJK_VISUAL_TWEAK = 1.00
```

中文偏大：

```python
CJK_VISUAL_TWEAK = 0.96
```

中文偏小：

```python
CJK_VISUAL_TWEAK = 1.04
```

不要调整 Anthropic 英文部分；这版脚本的核心就是保持 Anthropic 原样。

---

## 常见问题

### 1. 为什么不用 Noto Serif SC 做基准？

以 Noto 做基准时，手机系统 UI 的数字、标点、字体度量和 fallback 行为容易变样。最终表现可能是英文异常大、标点错位、整体系统 UI 变得不稳定。

### 2. 为什么只导入汉字，不导入中文标点？

中文标点属于系统 UI 中高频字符。导入后容易导致逗号、句号、冒号、引号、括号的风格和位置变化。只导入汉字更稳。

### 3. 为什么优先输出 OTF？

Anthropic 原始字体是 OTF。保持 OTF 路线可以减少不必要的轮廓格式转换。只有手机工具不支持 OTF 时，才考虑导出 TTF。

### 4. 为什么手机上预览正常，但某些 App 不生效？

部分 App 使用内置字体或 WebView 字体栈，不完全跟随系统字体。浏览器网页可以额外使用 CSS 或 Stylus 指定字体。

---

## 结论

最终可用方案是：

```text
Anthropic Serif Text Regular 原样保留
+
Noto Serif SC Regular 只补中文汉字
+
手机端用 zFonts / zFont 导入
+
Windows 端安装后用 noMeiryoUI 指定系统 UI 字体
```

这比“以 Noto 为基准导入 Anthropic 英文”的方案更稳定，也更符合最初想要的 Claude / Anthropic Serif 文字观感。
