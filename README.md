# pdf

English | [简体中文](README.zh-CN.md)

Pure-Lin PDF 1.4–2.0 parser, stream filter decoder, Standard Security Handler decryptor (R2/R3 RC4, R4 AES-128-CBC), RGBA software page rasterizer, and CJK/Latin text and structure extractor (`[pure]`, zero C dependencies, `lin >= 0.22.0`).

## Features

- **Document Structure**: Traditional `xref` tables, compressed `/Type /XRef` streams, `/Type /ObjStm` object streams, and incremental `/Prev` update chains (cycle- and depth-guarded).
- **Flat-Arena Object Model**: Zero recursive value-enum variants (`PdfObject` and `PdfOutlineItem` use flat `I32` arena indices).
- **6 Stream Filters** (with strict incremental byte budgets):
  - `FlateDecode` (via `lin-community/gzip` `ZlibDecompressWithLimit`, with PNG Predictors 10–15 and TIFF Predictor 2)
  - `ASCIIHexDecode`
  - `ASCII85Decode` (including `z` zero-tuple shortcut and `~>` EOD)
  - `LZWDecode` (`EarlyChange` 0 and 1)
  - `RunLengthDecode`
  - `DCTDecode` (delegated to `lin-community/image` `DecodeJpeg`)
- **Text & Structure Extraction**:
  - `ToUnicode` CMap decoding (`begincodespacerange`, `beginbfchar`, `beginbfrange`, UTF-16BE surrogate pairs, CJK + Latin)
  - Standard-14 `WinAnsiEncoding` & `MacRomanEncoding`
  - Positioned `TextSpan` runs (`x`, `y`, `width`, `height`, `fontSize`, `fontName`, `pageIndex`)
  - `/Info` `PdfMetadata`, hierarchical `PdfOutlineItem` bookmarks, and basic AcroForm `PdfFormField` values
- **Security Budgets (`PdfLimits`)**: Pre-allocation enforcement for `maxInputBytes`, `maxObjects`, `maxPages`, `maxNestDepth`, `maxContentDepth`, `maxStreamBytes`, `maxTotalDecodedBytes`, `maxObjStmObjects`, `maxCmapEntries`, `maxXrefRevisions`, and `maxRefFollowDepth`.
- **Standard Security Handler Decryption (`src/encrypt.lin`)**: `ParseWithPassword` supports R2/R3 RC4 and R4 AES-128-CBC decryption (`PdfDecryptContext`, `ComputeFileEncryptionKey`, `ComputeUserHash`, `AuthenticateUserPassword`, `DeriveObjectKey`, `DecryptPdfObjectBytes`, `DecryptArenaObject`).
- **Software Page Rasterization (`src/render.lin`)**: `RenderPageRgba(pageIndex, dpi)` and `RenderPageRgbaWithOptions(pageIndex, dpi, opts)` render PDF pages to RGBA8888 software buffers.
- **Immutable Concurrent Reads**: Parsed `PdfDocument` values are immutable and safe to share across concurrent `ExtractText`, `RenderPageRgba`, `Metadata`, `Outlines`, and `FormFields` calls.

## Requirements

- **Lin**: `>= 0.22.0-rc.1`
- **Dependencies**: `"lin-community/gzip" = ">=0.3.3"`, `"lin-community/image" = ">=0.2.3"`, `"lin-community/font" = ">=0.1.5"`

## Installation

```toml
[dependencies]
"lin-community/pdf" = "0.1.3"
```

## Quick Start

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

## Known Limitations

- **Encryption Scope**: R2/R3 RC4 and R4 AES-128-CBC decryption are implemented via `ParseWithPassword`; newer R5/R6 AES-256 revisions remain unsupported and return `PdfErrorKind.UnsupportedEncryption`.
- **Page Rasterization Scope**: `RenderPageRgba` / `RenderPageRgbaWithOptions` provide a pure-Lin software RGBA rasterizer covering basic page rendering; complex transparency groups, shadings, and advanced font programs are simplified.
- **Unsupported Filters & Features**: `JBIG2Decode`, `JPXDecode` (JPEG2000), `CCITTFaxDecode`, PKCS#7/CMS digital signature verification, XFA dynamic forms, JavaScript, complex BiDi shaping, and OCR are not supported.
- **Write / Edit**: This package is read-only. For write-only PDF 1.4 generation, use `lin-community/pdf-gen`.

## Performance Baselines

Apple Silicon (`aarch64-macos`), `Lin 0.22.0-rc.1` (`--opt speed`, `samples=5, warmup=50ms, time=200ms`):

| Benchmark | Workload | `0.1.2` | `0.1.3` | Speedup | Allocs (`0.1.3`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `BenchPdfParse50Pages` | Parse 50-page compressed PDF | 856.2 us (16.0 MB/s) | **371.9 us (37.0 MB/s)** | **2.30×** | 137.4 KB / 1221 (-67%) |
| `BenchPdfExtractTextCjk` | Extract `TextSpan`s from CJK+EN `ToUnicode` page | 1.2 ms | **878.6 us** | **1.37×** | 148.7 KB / 2392 |
| `BenchPdfFlatePredictDecode` | Decode 256 KiB `FlateDecode` + PNG Paeth stream | 2.8 ms (88.4 MB/s) | **2.1 ms (116.9 MB/s)** | **1.33×** | 1.0 MB / 35 |
| `BenchPdfRoundtripParseExtract` | Parse + extract multi-page `pdf-gen` fixture | 2.2 ms (2.8 MB/s) | **1.6 ms (3.8 MB/s)** | **1.38×** | 295.1 KB / 4386 |

New buffer-reuse APIs (`0.1.3`, `0 breaking`): `PdfDocument.ExtractTextInto(pageIndex, var dst)` and `PdfDocument.ExtractPlainTextInto(pageIndex, dst)`.

## License

Apache-2.0
