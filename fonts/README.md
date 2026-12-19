# Typosan 字体

Typosan 1.0.4 起会自动读取已签名的 [index.json](index.json)。从「主题 → 文档字体」选择新系列，也可以点击「刷新列表」或关闭自动检查。检查列表不会下载未选中的字体。

维护者通过 [listing.json](listing.json) 管理系列，参考[打包说明](https://github.com/sy007-spec/typosan/blob/main/FONT_PACKING.md)和[上架流程](https://github.com/sy007-spec/typosan/blob/main/FONT_PUBLISHING.md)。

* angler-2 为姜太公渔弦 2.0，默认正文字体。
* round-1 为姜太公智圆 1.0，可在主题中选择。

每个目录下的 catalog.json 列出文件名、大小和 SHA-256。regular 为常规，bold 为粗体，display 为标题，ext 为扩展汉字。每个 ZIP 包含字体、来源和对应许可，请随字体保留这些文件。客户端使用已验签的目录或内置记录验证压缩包及字体，只在应用内加载。
