# pdf

纯 Lin 实现的 PDF 1.4–2.0 解析器、流滤镜解码器与中英文文本/结构提取库（`[pure]`，零 C 依赖，`lin >= 0.21.3`）。

[English README](README.md)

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
- **只读并发安全**：解析完成的 `PdfDocument` 不可变，可安全跨多协程并发调用 `ExtractText`、`Metadata`、`Outlines` 与 `FormFields`。

## 安装

```toml
[dependencies]
"lin-community/pdf" = ">=0.1.0"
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

- **加密文档（`PdfErrorKind.UnsupportedEncryption`）**：`pdf@0.1.0` **不内置** RC4 / MD5 / AES-CBC 解密。凡包含 `/Encrypt` 字典的文档均安全返回 `PdfErrorKind.UnsupportedEncryption`。R2–R6 标准解密已划入 **`pdf@0.2.0`**（待上游 `std.crypto` 支持并经专项安全审计后落地）。
- **页面光栅化（`RenderPageRgba`）**：页面软件光栅化渲染（`RenderPageRgba` / `PdfRenderOptions`）已划入 **`pdf@0.2.0`**。`pdf@0.1.0` 保持零 `draw2d` 依赖，仅保留 `PdfRenderedPage` 占位结构供后续版本衔接。
- **暂不支持的滤镜与特性**：不支持 `JBIG2Decode`、`JPXDecode`（JPEG2000）、`CCITTFaxDecode`、PKCS#7/CMS 数字签名验签、XFA 动态表单、内嵌 JS、复杂 BiDi 排版与 OCR。
- **只读定位**：本包仅负责解析与提取；如需只写生成 PDF 1.4 文档，请搭配 `lin-community/pdf-gen`。

## 性能基线（Performance Baselines）

空闲机器串行实测结果（`lin bench 0.21.3 | aarch64-macos | samples=5, warmup=50ms, time=200ms`）：

| 基准项 | 负载描述 | 中位耗时 | 吞吐 | 分配 | 波动 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `BenchPdfParse50Pages` | 解析 50 页压缩内容流 PDF | 3.5 ms | 3.9 MB/s | 272.8 KB / 4795 | ±2.3% |
| `BenchPdfExtractTextCjk` | 提取 `ToUnicode` 中英文混排页 `TextSpan` | 3.3 ms | — | 295.7 KB / 4500 | ±0.9% |
| `BenchPdfFlatePredictDecode` | 解码 256 KiB `FlateDecode` + PNG Paeth 流 | 7.4 ms | 33.6 MB/s | 911.4 KB / 37 | ±2.3% |
| `BenchPdfRoundtripParseExtract` | `pdf-gen` 多页中英表格文档解析 + 全页提取 | 7.0 ms | 0.9 MB/s | 568.8 KB / 8665 | ±2.9% |

## 许可证

Apache-2.0
