# PDF Slicing Tool 使用说明

这是一个专门为Marp生成的PDF幻灯片设计的分割工具，可以根据日期标题自动提取特定章节。

## 安装依赖

```bash
pip install -r requirements.txt
```

## 使用方法

### 1. 查看所有可用章节

```bash
python slicing_pdf.py list-sections presentation.pdf
```

这会显示PDF中所有检测到的日期章节，包括页面范围和页数。

### 2. 提取特定章节

```bash
python slicing_pdf.py extract presentation.pdf "2025年09月15日"
```

这会提取标题包含"2025年09月15日"的章节，并保存为新的PDF文件。

### 3. 指定输出文件名

```bash
python slicing_pdf.py extract presentation.pdf "2025年09月15日" --output section.pdf
```

### 4. 查看帮助信息

```bash
python slicing_pdf.py --help
python slicing_pdf.py info
```

## 支持的标题格式

工具会自动识别以下格式的日期标题：

- 2025年09月15日
- 2024年12月25日
- 2023年01月01日

## 特性

- ✅ 自动检测章节边界
- ✅ 友好的命令行界面（基于typer）
- ✅ 美观的进度条和输出（基于rich）
- ✅ 支持模糊匹配标题
- ✅ 自动生成输出文件名
- ✅ 详细的错误处理和提示

## 注意事项

1. 确保PDF文件是由Marp生成的，包含标准的日期标题格式
2. 工具会在PDF的每一页中搜索日期模式，可能需要一些时间处理大文件
3. 输出文件会保存在与输入文件相同的目录中（除非指定了输出路径）
