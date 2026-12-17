佰赢彩票app下载官网 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

佰赢彩票app下载官网 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 鳳KM天華 【与阳光同行，与好运相伴】

![4G彩票购彩官方](https://cdn.dbimg.app/MQbKUTXa.jpg)

# Python 批量处理 TXT 文件教程：去重、排序、合并与关键词筛选

在日常办公和数据整理中，经常需要处理大量 TXT 文本文件，例如删除重复内容、清理空白行、合并多个文件、筛选关键词以及统计出现次数。

使用 Python 可以自动完成这些操作，无需安装第三方库，适用于 Windows 10 和 Windows 11 系统。

## 一、TXT 文件批量处理的常见需求

Python 可以实现以下功能：

- 删除重复关键词，保留原始顺序。
- 清理空白行和多余空格。
- 批量合并多个 TXT 文件。
- 按照关键词长度筛选内容。
- 统计关键词出现次数。
- 按照指定规则排列文本。

## 二、Python 实现文本去重

使用字典去重，可以删除重复内容，同时保留原始排列顺序。

```python
from pathlib import Path

lines = Path("input.txt").read_text(
    encoding="utf-8-sig"
).splitlines()

lines = [line.strip() for line in lines if line.strip()]

result = list(dict.fromkeys(lines))

Path("output.txt").write_text(
    "\n".join(result), encoding="utf-8"
)

print("去重完成！")
```

程序运行后会生成 output.txt，原始文件不会被修改。

## 三、批量合并多个 TXT 文件

将需要合并的 TXT 文件放入 data 文件夹，运行以下代码：

```python
from pathlib import Path

folder = Path("data")

with open("merged.txt", "w", encoding="utf-8") as output:
    for file in sorted(folder.glob("*.txt")):
        content = file.read_text(encoding="utf-8-sig")
        if content.strip():
            output.write(content.rstrip("\r\n") + "\n")

print("文件合并完成！")
```

程序会按照文件名称依次读取，并将内容统一保存到 merged.txt。

## 四、按照关键词长度筛选

使用 len() 函数可以快速筛选指定长度的关键词。

```python
result = [line for line in lines if len(line) == 4]
```

常用筛选方式：

- `len(line) == 3`：筛选3个字符。
- `len(line) == 5`：筛选5个字符。
- `len(line) >= 4`：筛选不少于4个字符。
- `len(line) <= 8`：筛选不超过8个字符。

## 五、关键词出现次数统计

利用 Counter 可以快速统计每条内容的出现次数。

```python
from collections import Counter

counts = Counter(lines)

for keyword, count in counts.most_common():
    print(keyword, count)
```

统计结果会按照出现次数从高到低排列。

## 六、常见问题

**1. TXT 文件出现乱码怎么办？**

检查文件编码，UTF-8 文件使用 `utf-8`，GBK 文件可以使用 `gbk`。

**2. 去重后如何保留原始顺序？**

使用 `list(dict.fromkeys(lines))` 即可。

**3. 是否需要安装第三方库？**

不需要，本文使用的功能均来自 Python 标准库。

**4. 如何防止原始文件丢失？**

建议将处理结果保存到新的 TXT 文件，不要直接覆盖原始文件。

![凤凰彩票首页(welcome)官方网站](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：央行部署会宁地震抗震救灾金融服务保障工作

2：我国加强医疗保障跨区域服务能力建设 医保钱包跨省结算覆盖范围持续扩大

3：全球领导人聚焦人工智能与国际安全 多边合作成为峰会议题

4：国际社会讨论人工智能对就业市场的影响 数字经济发展受到关注

5：我国深海钻探技术取得重要进展 海洋科学研究能力持续增强

6：赵乐际访问阿尔及利亚 中阿传统友好与合作关系受到关注

7：11月份国民经济运行总体平稳 工业生产与服务业保持增长

8：美国与印度在二十国集团峰会期间讨论贸易合作 临时协议取得进展

9：海南冬季旅游市场持续升温 冬季旅游消费成为关注话题

10：全球投资者关注美联储利率政策 美国国债与全球汇率走势受到影响

11：我国持续推进农业普查工作 为农业现代化发展提供数据支持

12：我国“海牛Ⅲ号”实现7742.5米超深水钻探突破 刷新相关世界纪录

13：国际社会关注人工智能生成内容的版权归属与法律责任

14：央行部署会宁地震抗震救灾金融服务保障工作

15：2026年即将进入收官阶段 年末消费、就业与民生保障受到关注

16：美国科技企业扩大人工智能基础设施投资 算力需求持续受到关注

17：中国记协发布十项举措 推动主流媒体优质IP建设

18：2026年国际乒联混合团体世界杯落幕 中国队实现四连冠

19：全球科技企业加快建设AI数据中心 云计算基础设施投资规模不断扩大

20：我国发布《全国社会保障基金境内投资管理办法》 优化基金投资范围

小知——📰更新时间：2026-12-18  00:15:44