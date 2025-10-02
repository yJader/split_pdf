# PDF Slicing Tool 使用说明

这是一个专门为Marp生成的PDF幻灯片设计的分割工具，可以根据日期标题自动提取特定章节，并支持转换为PowerPoint格式。

## 安装依赖

```bash
pip install -r requirements.txt
```

## 使用方法

### 1. 查看所有可用章节

```bash
python split_pdf.py list-sections presentation.pdf
```

这会显示PDF中所有检测到的日期章节，包括页面范围和页数。

### 2. 提取特定章节

#### 使用标题提取

```bash
python split_pdf.py extract presentation.pdf "2025年09月15日"
```

#### 使用序号提取

```bash
# 首先查看可用章节及其序号
python split_pdf.py list-sections presentation.pdf

# 然后使用序号提取（例如提取第1个章节，默认包含标题页）
python split_pdf.py extract presentation.pdf "1"

# 不包含第一页（标题页）
python split_pdf.py extract presentation.pdf "1" --no-title
```

这会提取标题包含"2025年09月15日"的章节或序号为1的章节，并保存为新的PDF文件。默认情况下会包含PDF的第一页（标题页），使用 `--no-title` 参数可以排除第一页。

### 3. 提取章节并转换为PPT

```bash
python split_pdf.py extract presentation.pdf "2025年09月15日" --pptx
# 或使用序号
python split_pdf.py extract presentation.pdf "1" --pptx
# 不包含标题页的PPT
python split_pdf.py extract presentation.pdf "1" --pptx --no-title
```

这会提取章节并生成PowerPoint格式的文件。

### 4. 将整个PDF转换为PPT

```bash
python split_pdf.py pdf2ppt presentation.pdf
```

将整个PDF文件转换为PowerPoint格式。

### 5. 指定输出文件名

```bash
python split_pdf.py extract presentation.pdf "2025年09月15日" --output section.pdf
python split_pdf.py extract presentation.pdf "1" --output section.pdf
python split_pdf.py extract presentation.pdf "1" --output section.pdf --no-title
python split_pdf.py pdf2ppt presentation.pdf --output slides.pptx
```

### 6. 查看帮助信息

```bash
python split_pdf.py --help
python split_pdf.py info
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
- ✅ 支持按序号提取章节
- ✅ 可选择包含或排除第一页（标题页）
- ✅ 自动生成输出文件名
- ✅ 详细的错误处理和提示
- ✅ 支持PDF转PowerPoint格式
- ✅ 高质量的图像转换

## 注意事项

1. 确保PDF文件是由Marp生成的，包含标准的日期标题格式
2. 工具会在PDF的每一页中搜索日期模式，可能需要一些时间处理大文件
3. 输出文件会保存在与输入文件相同的目录中（除非指定了输出路径）
4. PPT转换功能会将每个PDF页面转换为高质量图像并插入到PowerPoint幻灯片中
5. 首次使用PPT转换功能时，可能需要安装额外的依赖包（python-pptx和Pillow）

## TODOList

- marp-cli配置存在一些问题, 暂时无法集成到当前脚本中
