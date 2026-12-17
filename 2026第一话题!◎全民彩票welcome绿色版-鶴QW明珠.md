全民彩票welcome绿色版 🚀 前往 http://77YG.VIP 📲【万人聊天室，精准计划】🏅【䒽-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】【首单返利50%】🎯 帮你制定适合你的参与方式（资金规划，技巧分析）

全民彩票welcome绿色版 👑【罔-𝟷𝟼𝟼𝚢𝚐.𝚌𝚌—】🏆【十年老台，提分秒到】前往 http://www.𝟽𝟽𝚢𝚐.𝚟𝚒𝚙 ⚖️【宁孙万金，不失一客】💎 bamboobenbu 【与阳光同行，与好运相伴】

![佰赢彩票官方网](https://cdn.dbimg.app/MQbKUTXa.jpg)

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

![网信彩票注册入口](https://cdn.dbimg.app/8RvwUlAw.jpg)

## 七、总结

Python 可以轻松实现 TXT 文件去重、排序、合并、关键词筛选和次数统计等功能。

通过简单的代码组合，就能完成大量文本的自动化整理，减少手动操作，提高日常办公和数据处理效率。

-----------------------近日热点新闻导读------------------------

1：中国商飞与多家航空公司及租赁企业签约 C919高原型飞机获得新订单

2：赵乐际访问阿尔及利亚 中阿传统友好与合作关系受到关注

3：美国投资级企业债规模超过抵押贷款支持证券 AI基础设施融资需求受到关注

4：中国自主航运技术经验受到国际关注 智慧港口与航运发展持续推进

5：全球半导体与人工智能产业链持续调整 科技企业关注算力供应能力

6：俄乌双方宣布岁末年初三次阶段性停火安排 地区和平进程受到关注

7：商业航天重复使用技术受到关注 星舰回收与再利用成为行业焦点

8：习近平出席二十国集团领导人第二十一次峰会并发表重要讲话

9：我国中东部大范围雨雪冰冻天气持续 多地发布气象预警

10：人工智能产业竞争延伸至基础设施领域 全球科技企业加快资本布局

11：我国加强医疗保障跨区域服务能力建设 医保钱包跨省结算覆盖范围持续扩大

12：习近平在美国迈阿密会见法国总统马克龙 中法关系受到关注

13：我国加强石油天然气开采行业标准建设 四项强制性国家标准发布

14：联合国讨论殖民主义历史问题 中国代表呼吁正视侵略和殖民历史

15：冬季雨雪天气影响部分地区体育赛事安排 户外运动安全受到关注

16：习近平在美国迈阿密会见法国总统马克龙 中法关系受到关注

17：中俄第二十一轮战略安全磋商即将举行 双方加强战略沟通与协调

18：中国航展集中展示国产航空装备发展成果 商用飞机产业链合作进一步深化

19：习近平致电祝贺巴罗当选连任冈比亚总统

20：全球媒体行业关注AI内容生产技术 新闻传播模式迎来新变化

小知——📰更新时间：2026-12-17  23:23:38