# SoMark MCP Server

[English](README.md) | [中文](README_CN.md)

基于 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) 的 **SoMark 文档解析服务器**，支持将 PDF 和图片文件高精度解析为 Markdown、JSON 格式。

## 快速开始

**1. 将以下配置添加到你的 MCP 客户端**（Claude Desktop、VS Code、Cursor 等）：

```json
{
    "mcpServers": {
        "somark": {
            "command": "npx",
            "args": ["-y", "somark-mcp"]
        }
    }
}
```

**2. 登录。** 让 AI 助手登录 SoMark，或直接让它解析文件。它会在浏览器里打开授权页，并给出一个请求码。请核对页面上的请求码是否一致，选择项目并同意授权。

**3. 完成！** 让你的 AI 助手解析任意 PDF 或图片文件即可。登录一次最长可用 30 天。

购买 API 套餐：[somark.cn/workbench/purchase](https://somark.cn/workbench/purchase)（中国大陆）或 [somark.ai/studio/purchase](https://somark.ai/studio/purchase)（中国大陆以外，含中国台湾、中国香港、中国澳门）。

## 登录与凭证

- 会话保存在系统凭据库（Windows 凭据管理器、macOS 钥匙串、Linux Secret Service），不写入文件、日志或对话。
- 会话只发往你登录的那个 SoMark 地址。
- 设置了 `SOMARK_API_BASE_URL` 时按它选站点，否则按本机语言（中文：somark.cn；其他：somark.ai）。要用另一个站点，告诉助手即可。
- 助手不应要求你把 Key 或令牌粘贴到对话里。

**改用 API Key。** 没有凭据库的环境（例如容器），请在 MCP 客户端配置里设置 `SOMARK_API_KEY`。Key 在 [somark.cn/workbench/apikey](https://somark.cn/workbench/apikey)（中国大陆）或 [somark.ai/workbench/apikey](https://somark.ai/workbench/apikey)（中国大陆以外，含中国台湾、中国香港、中国澳门）获取。

```json
"env": {
    "SOMARK_API_KEY": "your-api-key-here",
    "SOMARK_API_BASE_URL": "https://somark.cn/api/v1"
}
```

登录和 API Key 同时存在时，用配置时间更晚的那一种。`auth_status` 会说明当前用的是哪一种。

## API 地址配置

只有使用 API Key 或要固定区域时才需要设置，登录会话自带地址。设置 `SOMARK_API_BASE_URL` 环境变量选择服务器区域：

| 地区                                                           | `SOMARK_API_BASE_URL`               |
| -------------------------------------------------------------- | ----------------------------------- |
| 中国大陆（使用 API Key 时的默认值）                            | `https://somark.cn/api/v1`          |
| 中国大陆以外（含中国台湾、中国香港、中国澳门）                 | `https://somark.ai/api/v1`          |

各区域的相关地址：

| 域名          | API 地址                    | 网站                      | 文档                         | 购买                                              |
| ------------- | --------------------------- | ------------------------- | ---------------------------- | ------------------------------------------------- |
| `somark.cn`   | `https://somark.cn/api/v1`  | `https://somark.cn`       | `https://docs.somark.cn`     | [somark.cn/workbench/purchase](https://somark.cn/workbench/purchase) |
| `somark.ai`   | `https://somark.ai/api/v1`  | `https://somark.ai`       | `https://docs.somark.ai`     | [somark.ai/studio/purchase](https://somark.ai/studio/purchase) |

## OXR Free API 与私有化部署

文档会发往以下三种服务之一，与 SoMark CLI 的 `somark use` 一致。只有一组地址和 Key，即 `SOMARK_API_BASE_URL` 和 `SOMARK_API_KEY`，使用哪种服务由地址决定：

| `SOMARK_API_BASE_URL` | 文档发往 | 凭据 |
| --- | --- | --- |
| 未设置，或 SoMark 官方地址 | SoMark API | 登录或 `SOMARK_API_KEY` |
| `https://free-oxr.somark.cn/api/v1`（或 `.ai`） | OXR Free API | 不需要。单个文件不超过 10 MB、20 页，仅支持 PDF、PNG、JPG、JPEG、BMP、TIF、TIFF、WebP |
| 其他地址 | 你的私有化部署 | `SOMARK_API_KEY`（部署需要时） |

```json
"env": {
    "SOMARK_API_BASE_URL": "https://your-host/api/v1",
    "SOMARK_API_KEY": "your-private-key"
}
```

- `SOMARK_API_KEY` 属于 `SOMARK_API_BASE_URL`，只发往该地址：与私有化部署一起配置时，不会发往 SoMark API。登录会话也不会发往 OXR Free API 或私有化部署。
- 也可以让助手临时切换服务（`use_mode` 工具），服务重启后失效。切换时地址和 Key 一起替换：新地址不带 Key，除非它就是 `SOMARK_API_BASE_URL`；用 `set_api_key` 设置的 Key 会在下一次切换时丢弃。
- 登录会切回 SoMark API，同样在服务重启后失效；退出登录则恢复客户端配置。
- 这两个环境变量与 SoMark MCP 1.0 相同，原有配置可以继续使用。

## 可选解析功能

两个功能默认都关闭，只有你提出要求时 AI 才会打开。大多数文档不需要。

| 功能 | 什么时候需要 | 可以这样说 | 打开后的变化 |
| --- | --- | --- | --- |
| 页面方向矫正（`enable_page_rotate`） | 扫描件或拍照的页面横置或倒置，或者解析出来文字错乱、顺序不对 | “页面是倒的，打开页面方向矫正再解析” | 解析前先把页面转正，返回的坐标仍以原页面为准 |
| 字符级回溯（`enable_word_tracing`） | 需要逐字定位，例如在原文上高亮某个词、点击跳转到原文位置 | “解析这个文件，打开字符级回溯” | JSON 结果里多出每个字符的坐标 |

- 页面方向不对时，请在解析前就说明：同一个文件重新解析会再次消耗额度。
- 字符级回溯会让结果增大数倍，并且全部进入对话。长文档可能超出客户端能接收的上限，建议只用于短文档。长文档请用 [SoMark CLI](https://github.com/SoMarkAI/somark-js) 的 `--word-tracing`，结果会存成文件。
- 私有化部署需要自身支持这两个功能。

## 可用工具

### `login`

通过浏览器登录。立即返回链接和请求码，你同意授权后登录在后台完成。

| 参数           | 类型             | 必填 | 默认值   | 说明                                             |
| -------------- | ---------------- | ---- | -------- | ------------------------------------------------ |
| `region`       | `"cn" \| "global"` | 否 | 见上文   | SoMark 站点：`cn`（国内站 somark.cn）或 `global`（海外站 somark.ai） |
| `open_browser` | boolean          | 否   | `true`   | 在运行本服务的机器上打开浏览器                   |
| `device_label` | string           | 否   | 本机名称 | 在 SoMark 授权列表里显示的名称                   |

### `auth_status`

说明当前会用哪种凭证：登录会话、API Key，或都没有。

| 参数           | 类型   | 必填 | 默认值 | 说明                                 |
| -------------- | ------ | ---- | ------ | ------------------------------------ |
| `wait_seconds` | number | 否   | `0`    | 等待进行中的登录完成的秒数（最多 45） |

### `logout`

撤销本机的登录，并从系统凭据库删除。

### `check_api_key`

`auth_status` 的旧名称，为兼容保留。

### `get_usage`

查询账户剩余页数和各项目已用页数。可选参数 `project_id`、`start_date`、`end_date`（YYYY-MM-DD），只筛选已用页数。

### `set_api_key`

在服务重启前改用指定的 API Key。当前使用私有化部署时，Key 发往该部署；否则用于 SoMark API，并取代浏览器登录。请优先使用 `login`，或在客户端配置里设置 `SOMARK_API_KEY`：传给这个工具的 Key 会出现在对话里。

| 参数      | 类型   | 必填 | 说明                |
| --------- | ------ | ---- | ------------------- |
| `api_key` | string | 是   | 你的 SoMark API Key |

### `use_mode`

在服务重启前切换使用的服务。只有你要求切换时，助手才会调用。

| 参数       | 类型                          | 必填 | 说明 |
| ---------- | ----------------------------- | ---- | ---- |
| `mode`     | `"api" \| "oxr" \| "private"` | 是   | `api`：SoMark API。`oxr`：OXR Free API。`private`：私有化部署 |
| `base_url` | string                        | 否   | 仅用于 `private`，且此时必填：私有化部署的 API 地址。不会沿用之前的地址 |

`oxr` 使用你所在站点的 OXR Free API：`SOMARK_API_BASE_URL`、登录或系统语言指向 somark.ai 时用 `free-oxr.somark.ai`，否则用 `free-oxr.somark.cn`。

### `extract_document`

将 PDF 或图片文件（PNG、JPG、JPEG、BMP、TIFF、JP2、DIB、PPM、PGM、PBM、GIF、HEIC、HEIF、WebP、XPM、TGA、DDS、XBM）解析为 `markdown`、`json` 格式。

| 参数              | 类型                          | 必填 | 默认值               | 说明                                                     |
| ----------------- | ----------------------------- | ---- | -------------------- | -------------------------------------------------------- |
| `file_path`       | string                        | 是   | —                    | PDF 或图片文件的绝对路径                                 |
| `output_formats`  | `Array<"json" \| "markdown">` | 否   | ["json", "markdown"] | 输出格式列表。允许值：`json`、`markdown`。不允许重复值。 |
| `element_formats` | object                        | 否   | 见下文               | 元素渲染格式配置。                                       |
| `feature_config`  | object                        | 否   | 见下文               | 提取选项配置。                                           |

**`element_formats` 字段：**

- `image`：`"url" | "base64" | "none"`，默认 `url`
- `formula`：`"latex" | "mathml" | "ascii"`，默认 `latex`
- `table`：`"html" | "markdown" | "image"`，默认 `html`
- `cs`：`"image"`，默认 `image`

**`feature_config` 字段：**

- `enable_text_cross_page`：boolean，默认 `false`
- `enable_table_cross_page`：boolean，默认 `false`
- `enable_title_level_recognition`：boolean，默认 `false`
- `enable_inline_image`：boolean，默认 `true`
- `enable_table_image`：boolean，默认 `true`
- `enable_image_understanding`：boolean，默认 `true`
- `keep_header_footer`：boolean，默认 `false`
- `enable_word_tracing`：boolean，默认 `false`。字符级回溯：JSON 的文本类块增加 `chars`（`[start, end, x1, y1, x2, y2]`），开启后自动输出 `json`，返回内容会增大数倍
- `enable_page_rotate`：boolean，默认 `false`。页面方向矫正：解析前把横置或倒置的页面转正

**支持的文件格式：**

- PDF (`.pdf`)
- PNG (`.png`)
- JPEG (`.jpg`、`.jpeg`)
- BMP (`.bmp`、`.dib`)
- TIFF (`.tiff`、`.tif`)
- JPEG 2000 (`.jp2`)
- Portable Pixmap (`.ppm`)
- Portable Graymap (`.pgm`)
- Portable Bitmap (`.pbm`)
- GIF (`.gif`)
- HEIC (`.heic`)
- HEIF (`.heif`)
- WebP (`.webp`)
- X PixMap (`.xpm`)
- Targa (`.tga`)
- DirectDraw Surface (`.dds`)
- X BitMap (`.xbm`)

**使用示例：**

```json
// 将 PDF 解析为 Markdown
{
  "file_path": "/path/to/document.pdf",
  "output_formats": ["markdown"]
}

// 将图片解析为 JSON
{
  "file_path": "/path/to/image.png",
  "output_formats": ["json"]
}
```

## 开发

```bash
pnpm install          # 安装依赖
pnpm build            # 构建项目
pnpm exec tsc --noEmit  # 类型检查
```

### 测试

```bash
pnpm test:auth        # 登录与凭证测试（离线）
pnpm test             # 完整 MCP 服务器测试（需要 SOMARK_API_KEY）
pnpm test:api         # API 连接测试
```

## 常见问题

| 问题                     | 解决方案                                                                                                     |
| ------------------------ | ------------------------------------------------------------------------------------------------------------ |
| "Not logged in to SoMark" | 让助手登录，或在 MCP 客户端配置中添加 `SOMARK_API_KEY`                                                       |
| "系统凭据库不可用"       | 改用 `SOMARK_API_KEY`。登录会话不会保存到普通文件                                                            |
| 连接问题                 | 确认 [somark.cn](https://somark.cn) / [somark.ai](https://somark.ai)（根据地区选择）可以访问。中国大陆以外（含中国台湾、中国香港、中国澳门）请设置 `SOMARK_API_BASE_URL=https://somark.ai/api/v1`。 |
| 不支持的文件格式         | 支持 PDF、PNG、JPG、JPEG、BMP、TIFF、JP2、DIB、PPM、PGM、PBM、GIF、HEIC、HEIF、WebP、XPM、TGA、DDS、XBM 格式 |

## 许可证

ISC
