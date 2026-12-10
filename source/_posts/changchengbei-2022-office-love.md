---
title: 长城杯2022 （办公室恋情）
date: 2026-12-10 22:40:00
tags:
  - CTF
  - Misc
  - 长城杯
  - 隐写
categories:
  - CTF
  - WriteUp
---

> 2022 年第二届“长城杯”网络安全大赛 Misc 题，原题名《办公室爱情》。
> 附件三个文件：`沃德.docx`、`皮迪符.pdf`、`皮皮特的外套.zip`。
> 考点：OOXML 隐藏文字 → wbStego PDF 隐写 → ZipCrypto 解密 → 七进制色块编码。

## 题目信息

| 项目 | 内容 |
| --- | --- |
| 赛事 | 2022 第二届长城杯（Misc） |
| 题目 | 办公室爱情 / 办公室恋情 |
| 附件 | 沃德.docx、皮迪符.pdf、皮皮特的外套.zip |
| 最终 flag | `flag{10ve_exCe1_!!!}` |

文件名是谐音梗：**沃德 = Word，皮迪符 = PDF，皮皮特 = PPT**，合起来就是“办公室爱情”。

整体链路：

```
沃德.docx ──白字+隐藏文字──> True_lOve_ + i2_supReMe
                                      │ 拼接
                                      ▼
皮迪符.pdf ──wbStego 隐写──> this_is_pAssw0rd@!
                                      │
                                      ▼
皮皮特的外套.zip ──解压──> 皮皮特.pptx
                                      │ 76 页纯色块
                                      ▼
                          七进制 → ASCII → flag{10ve_exCe1_!!!}
```

---

## 一、Word：白字与隐藏文字

`沃德.docx` 正文是 8 篇散文诗，直接读没有任何异常。但 docx 本质是 ZIP 包，正文在 `word/document.xml` 里，出题人用了两种“看不见”的手法：

- `w:color="FFFFFF"`：白字白底；
- `<w:vanish/>`：隐藏文字（不打印）。

最快的办法是把它当压缩包拆开搜关键字：

```bash
7z x 沃德.docx -oword_x
grep -o 'password[^<]*' word_x/word/document.xml
```

得到两段：

```
password1:True_lOve_
password12:i2_supReMe
```

> 图形界面做法：Word「文件 → 选项 → 显示 → 显示隐藏文字」，再全选即可看到白字。

`password1` 与 `password12` 的数字在暗示：**两段要拼接**。

```
True_lOve_i2_supReMe
```

---

## 二、PDF：wbStego 隐写

`皮迪符.pdf` 是 2010 年一篇《PHP 漏洞全解》的排版稿，正文毫无异常 —— 这正是“盲猜 PDF 隐写”的理由。它用的是经典工具 **wbStego4open** 的 PDF 载体。

用 wbStego4open 解码：

1. 运行 `wbStego4.3open.exe`，向导里选 **Decode**；
2. 载体文件选 `皮迪符.pdf`；
3. passphrase 填上一步拼接的 `True_lOve_i2_supReMe`；
4. 指定输出位置，得到一个隐藏的 `.txt`。

内容就是 ZIP 的密码：

```
this_is_pAssw0rd@!
```

> 注意：这一串**不是** Word 里那两段密码，拼接后的 `True_lOve_i2_supReMe` 是给 PDF 的，不要拿去解压 ZIP。

wbStego 是 GPL 开源软件，算法在 `PDFInsert.pas` 与 `EncryptedDataFile.pas` 里，也可以直接移植成脚本，不必装 GUI：

- **载体层**：在 `obj … endobj` 之外，每个 `0x0D`(CR) 前面的 8 个字节就是 1 bit，`0x09`(TAB)=1、`0x20`(空格)=0，高位在前；前 3 字节是数据长度。
- **数据层**：首字节是 ControlByte（`0x80`=Crypt、`0x40`=Mix、`0x01`=密码校验位），本题为 `0x40`，只需按密码字符低 4 位分块做矩阵转置还原；内层格式为 `3 字节扩展名 + 内容`。

移植后的效果：

```
[*] 隐藏流 22 字节，ControlByte=0x40 (Crypt=0 Mix=1 TransmitParity=0)
[*] 隐藏文件类型: .txt
[*] 隐藏内容: this_is_pAssw0rd@!
```

---

## 三、ZIP：解密压缩包

```bash
7z x 皮皮特的外套.zip -p"this_is_pAssw0rd@!"
```

验证：

```bash
7z t 皮皮特的外套.zip -p"this_is_pAssw0rd@!"
# Everything is Ok
```

得到 `皮皮特.pptx`（ZIP 内文件名是 GBK 编码，部分工具显示乱码，不影响解压）。

---

## 四、PPT：彩虹七进制

打开 PPT 会发现 **76 页幻灯片全是纯色块**，一共 8 种颜色 —— 红橙黄绿青蓝紫加白色。把颜色映射成七进制数字，白色作分隔符：

| 颜色 | RGB | 七进制 |
| --- | --- | --- |
| 红 | (255,0,0) | 0 |
| 橙 | (255,165,0) | 1 |
| 黄 | (255,255,0) | 2 |
| 绿 | (0,255,0) | 3 |
| 青 | (1,225,254) | 4 |
| 蓝 | (0,0,255) | 5 |
| 紫 | (139,0,255) | 6 |
| 白 | (255,255,255) | 分隔符 |

规则：按页码顺序读颜色，白色分隔，**每三个颜色组成一个七进制数，转十进制再转 ASCII**。

按页序读出的颜色序列（76 页）：

```
黄红青 白 黄橙绿 白 橙紫紫 白 黄红蓝 白 黄绿青 白 橙红红 白 紫紫 白 黄黄紫 白
黄红绿 白 橙紫青 白 黄红绿 白 黄绿橙 白 橙黄青 白 黄红绿 白 橙红红 白 橙紫青 白
青蓝 白 青蓝 白 青蓝 白 黄绿紫 白
```

解码过程（节选）：

| 颜色组 | 七进制 | 十进制 | 字符 |
| --- | --- | --- | --- |
| 黄红青 | 204 | 102 | f |
| 黄橙绿 | 213 | 108 | l |
| 橙紫紫 | 166 | 97 | a |
| 黄红蓝 | 205 | 103 | g |
| 黄绿青 | 234 | 123 | { |
| 橙红红 | 100 | 49 | 1 |
| 紫紫 | 66 | 48 | 0 |
| 黄黄紫 | 226 | 118 | v |
| … | | | |
| 青蓝 | 45 | 33 | ! |
| 黄绿紫 | 125 | 125 | } |

> 小细节：位数不一定凑满 3 位，比如 `紫紫` = 6×7+6 = 48 → `0`，`青蓝` = 4×7+5 = 33 → `!`。

也可以直接读 pptx 里每页引用的图片取像素来解：

```python
import io, re, zipfile
from PIL import Image

COLOR = {(255,0,0):0, (255,165,0):1, (255,255,0):2, (0,255,0):3,
         (1,225,254):4, (0,0,255):5, (139,0,255):6, (255,255,255):None}

z = zipfile.ZipFile("皮皮特.pptx")
pres = z.read("ppt/presentation.xml").decode()
rels = z.read("ppt/_rels/presentation.xml.rels").decode()
rid2t = dict(re.findall(r'Id="([^"]+)"[^>]*Target="([^"]+)"', rels))

img = {}
for n in range(1, 9):
    im = Image.open(io.BytesIO(z.read(f"ppt/media/image{n}.png"))).convert("RGB")
    img[f"image{n}.png"] = COLOR[im.getpixel((0, 0))]

seq = []
for rid in re.findall(r'<p:sldId [^>]*r:id="([^"]+)"', pres):
    t = rid2t[rid]
    if not t.startswith("ppt/"):
        t = "ppt/" + t.replace("../", "")
    d, f = t.rsplit("/", 1)
    srels = z.read(f"{d}/_rels/{f}.rels").decode()
    seq.append(img[re.search(r'Target="\.\./media/([^"]+)"', srels).group(1)])

out, group = "", []
for d in seq + [None]:
    if d is None:
        if group:
            v = 0
            for x in group:
                v = v * 7 + x
            out += chr(v)
        group = []
    else:
        group.append(d)
print(out)
```

---

## 五、Flag

```
flag{10ve_exCe1_!!!}
```

`10ve exCe1` ≈ **love excel**，呼应“办公室爱情”。

---

## 小结

这题把三个 Office 格式串成一条链，每一步都是不同领域的经典手法：

1. **docx**：白字 + `w:vanish` 隐藏文字，直接拆包搜 `password` 最快；
2. **pdf**：wbStego4open 隐写，密码来自上一步的拼接；
3. **zip**：拿隐写结果当密码解压，ZipCrypto 无需爆破；
4. **pptx**：色块 → 七进制 → ASCII，考的是观察力和进制转换。

三个容易踩的坑：

- 两段密码要拼接；
- 拼接结果是给 PDF 的，不是给 ZIP 的；
- PPT 里白块是分隔符，不参与数字计算。
