# 定长船单版式的无损读写编译

演练记录为 UTF-8 字节。偏移从零起、上界不含。显示列契约为汉字占两格、ASCII 一格。选择栏中的空格可被两个旧版式接收。xor8 验证行尾之前的原始字节。 校验值写成两位十六进制 ASCII。records.json 的 hex 是整条记录的原始字节。

## 准备资料

`inputs` 保存本地合成源文本与独立运行场景。输入采用 UTF-8。JSON 资料记录目标能力、输入样本或演练事件。清单把每份文件与其内容绑定。

本机使用 Python 3.11 与标准库。资料清点与入口检查可直接运行。

```sh
python3 inventory.py inputs
python3 -m unittest discover -s tests -v
```
