4g彩票官网版 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

4g彩票官网版 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 麟BD雲海 【与阳光同行，与好运相伴】

![5G彩票-官方app](https://cdn.dbimg.app/MQbKUTXa.jpg)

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

![凤凰彩票彩票app官网](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：我国发布《全国社会保障基金境内投资管理办法》 优化基金投资范围

2：联合国讨论殖民主义历史问题 中国代表呼吁正视侵略和殖民历史

3：俄罗斯表示将在特定节日期间实施阶段性停火安排

4：大熊猫旅居海外后的回国安排受到关注 中外动物保护交流持续推进

5：中国常驻联合国副代表呼吁防止军国主义卷土重来

6：中国与塞浦路斯建交55周年 两国领导人互致贺电

7：我国推动重复使用火箭标准化建设 商业航天产业链迎来新发展机遇

8：美国与越南签署贸易文件 双方推进互惠贸易协议谈判

9：海南冬季旅游市场持续升温 冬季旅游消费成为关注话题

10：甘肃白银市会宁县发生5.8级地震 多地开展抗震救灾工作

11：11月末我国广义货币M2余额达到361.04万亿元 金融支持实体经济持续加强

12：11月份国民经济运行总体平稳 工业生产与服务业保持增长

13：11月份装备制造业增加值同比增长10.2% 制造业转型升级持续推进

14：全球投资者关注二十国集团峰会成果 国际贸易与经济增长成为市场议题

15：11月份国民经济运行总体平稳 工业生产与服务业保持增长

16：中俄第二十一轮战略安全磋商即将举行 双方加强战略沟通与协调

17：2026年国际乒联混合团体世界杯落幕 中国队实现四连冠

18：17日起我国新一轮大范围低温雨雪冰冻天气将来袭

19：多地迎来大范围雨雪和明显降温 冬季取暖与道路交通安全受到关注

20：我国推动电力系统公平开放 新能源并网与电力市场建设受到关注

小知——📰更新时间：2026-12-18  02:01:40