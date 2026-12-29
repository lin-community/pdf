# pdf

[English](README.md) | 简体中文

纯 Lin 实现的 PDF 1.4–2.0 解析器、流滤镜解码器、标准安全处理器解密器（R2/R3 RC4、R4 AES-128-CBC）、RGBA 软件页面光栅化器与中英文文本/结构提取库（`[pure]`，零 C 依赖，`lin >= 0.22.0`）。

## 核心特性

- **文档结构解析**：传统 `xref` 表、压缩交叉引用流（`/Type /XRef`）、压缩对象流（`/Type /ObjStm`）与多段增量 `/Prev` 更新链（内置防环与修订深度限制）。
- **扁平 Arena 对象模型**：严禁值类型自递归枚举（`PdfObject` 与 `PdfOutlineItem` 均使用扁平 `I32` 索引池）。
- **6 类流滤镜**（全链路实时强制解压预算）：
  - `FlateDecode`（委托 `lin-community/gzip` `ZlibDecompressWithLimit`，支持 PNG Predictor 10–15 与 TIFF Predictor 2）
  - `ASCIIHexDecode`
  - `ASCII85Decode`（支持 `z` 全零压缩与 `~>` 结束符）
  - `LZWDecode`（支持 `EarlyChange` 0 与 1）
  - `RunLengthDecode`
  - `DCTDecode`（委托 `lin-community/image` `DecodeJpeg`）
- **文本与结构提取**：
  - `ToUnicode` CMap 解码（`begincodespacerange`、`beginbfchar`、`beginbfrange`、UTF-16BE 代理对、中英文混排）
  - Standard-14 `WinAnsiEncoding` 与 `MacRomanEncoding`
  - 带坐标、字号、字体名与页码的 `TextSpan` 列表
  - `/Info` `PdfMetadata` 元数据、层级书签 `PdfOutlineItem` 与基础 AcroForm `PdfFormField`
- **分配前安全预算（`PdfLimits`）**：严格执行 `maxInputBytes`、`maxObjects`、`maxPages`、`maxNestDepth`、`maxContentDepth`、`maxStreamBytes`、`maxTotalDecodedBytes`、`maxObjStmObjects`、`maxCmapEntries`、`maxXrefRevisions` 与 `maxRefFollowDepth`。
- **标准安全处理器解密（`src/encrypt.lin`）**：`ParseWithPassword` 支持 R2/R3 RC4 与 R4 AES-128-CBC 解密（`PdfDecryptContext`、`ComputeFileEncryptionKey`、`ComputeUserHash`、`AuthenticateUserPassword`、`DeriveObjectKey`、`DecryptPdfObjectBytes`、`DecryptArenaObject`）。
- **软件页面光栅化（`src/render.lin`）**：`RenderPageRgba(pageIndex, dpi)` 与 `RenderPageRgbaWithOptions(pageIndex, dpi, opts)` 将 PDF 页面渲染为 RGBA8888 软件缓冲。
- **只读并发安全**：解析完成的 `PdfDocument` 不可变，可安全跨多协程并发调用 `ExtractText`、`RenderPageRgba`、`Metadata`、`Outlines` 与 `FormFields`。

## 环境要求

- **Lin**：`>= 0.22.0-rc.1`
- **依赖**：`"lin-community/gzip" = ">=0.3.3"`、`"lin-community/image" = ">=0.2.3"`、`"lin-community/font" = ">=0.1.5"`

## 安装

```toml
[dependencies]
"lin-community/pdf" = "0.1.3"
```

## 快速开始

```lin
import pdf

pub fun InspectPdf(bytes: Slice[U8]) -> Unit ! pdf.PdfError {
	let opts = pdf.PdfOptions{
		limits: pdf.PdfLimits.Default()
		strictXref: false
	}
	let doc = try pdf.PdfDocument.Parse(bytes, opts)
	Println("PDF " + doc.Version() + ", pages: " + doc.PageCount().ToString())
	let meta = doc.Metadata()
	Println("Title: " + meta.title)

	let spans = try doc.ExtractText(0)
	var i: I64 = 0
	for i < spans.Len() {
		let sp = spans[i]
		Println("(" + sp.x.ToString() + ", " + sp.y.ToString() + ") " + sp.text)
		i += 1
	}
	.Ok(.())
}
```

## 已知限制（Known Limitations）

- **加密范围**：已通过 `ParseWithPassword` 支持 R2/R3 RC4 与 R4 AES-128-CBC 解密；更新的 R5/R6 AES-256 修订版暂不支持，返回 `PdfErrorKind.UnsupportedEncryption`。
- **页面光栅化范围**：`RenderPageRgba` / `RenderPageRgbaWithOptions` 提供纯 Lin 软件 RGBA 光栅化渲染；复杂透明组、渐变着色与高级字体程序会做简化处理。
- **暂不支持的滤镜与特性**：不支持 `JBIG2Decode`、`JPXDecode`（JPEG2000）、`CCITTFaxDecode`、PKCS#7/CMS 数字签名验签、XFA 动态表单、内嵌 JS、复杂 BiDi 排版与 OCR。
- **只读定位**：本包仅负责解析与提取；如需只写生成 PDF 1.4 文档，请搭配 `lin-community/pdf-gen`。

## 性能基线（Performance Baselines）

Apple Silicon（`aarch64-macos`），`Lin 0.22.0-rc.1`（`--opt speed`，`samples=5, warmup=50ms, time=200ms`）：

| 基准项 | 负载描述 | `0.1.2` | `0.1.3` | 加速比 | 分配（`0.1.3`） |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `BenchPdfParse50Pages` | 解析 50 页压缩内容流 PDF | 856.2 us (16.0 MB/s) | **371.9 us (37.0 MB/s)** | **2.30×** | 137.4 KB / 1221 (-67%) |
| `BenchPdfExtractTextCjk` | 提取 `ToUnicode` 中英文混排页 `TextSpan` | 1.2 ms | **878.6 us** | **1.37×** | 148.7 KB / 2392 |
| `BenchPdfFlatePredictDecode` | 解码 256 KiB `FlateDecode` + PNG Paeth 流 | 2.8 ms (88.4 MB/s) | **2.1 ms (116.9 MB/s)** | **1.33×** | 1.0 MB / 35 |
| `BenchPdfRoundtripParseExtract` | `pdf-gen` 多页中英表格文档解析 + 全页提取 | 2.2 ms (2.8 MB/s) | **1.6 ms (3.8 MB/s)** | **1.38×** | 295.1 KB / 4386 |

`0.1.3` 新增缓冲区复用接口（`0 breaking`）：`PdfDocument.ExtractTextInto(pageIndex, var dst)` 与 `PdfDocument.ExtractPlainTextInto(pageIndex, dst)`。

## 许可证

Apache-2.0
