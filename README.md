# 可话动态导出工具 (KeHua Export Tool)

一个用于将可话APP的导出数据转换为Markdown格式的工具，方便用户更好地阅读和管理自己的动态内容。

## 功能特点

- 自动解压以"可话-个人动态-"开头的zip文件
- 将文本格式的动态内容转换为Markdown格式
- 自动处理动态中的图片引用，生成正确的Markdown图片链接
- 支持视频内容的HTML标签引用
- 正确处理中文编码问题

## 使用方法

1. 将可话APP导出的zip文件放置到脚本同目录下
2. 运行 `extract_dynamics.py` 脚本来解压文件
3. 运行 `convert_to_md.py` 脚本来转换文本为Markdown格式

### 依赖

- Python 3.x
- 无需额外安装库，使用Python标准库

### 文件说明

- `extract_dynamics.py`: 解压可话导出的zip文件
- `convert_to_md.py`: 将文本内容转换为Markdown格式，并处理图片/视频引用
- `README.md`: 项目说明文件

## 工作流程

1. 解压以"可话-个人动态-"开头的zip文件
2. 遍历"我的动态"目录下的年份目录
3. 将"XXXX年-动态内容.txt"文件转换为"XXXX年-动态内容.md"
4. 将文本中的`[图片：filename.jpeg]`格式转换为`![filename.jpeg](relative_path)`
5. 生成的Markdown文件保持图片和视频的正确引用

## 注意事项

- 确保zip文件位于脚本同目录下
- 解压后的目录结构应保持原样，以确保脚本能正确找到相关文件
- 源文件编码将自动识别（UTF-8或GBK）

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

## 作者信息

- 作者姓名：黄荣彬
- 联系邮箱：2607037721@qq.com
- GitHub项目链接：https://github.com/honor260703/ENSP---MobaXterm---Session---AutoCreator
