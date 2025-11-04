# CharaCoder 🎭

让你的代码助手拥有独特的人格！CharaCoder 提供多种角色风格的代码问答数据集，让编程变得更有趣。

## 📖 简介

CharaCoder 是一个多角色风格的代码生成数据集项目。我们将传统的代码问答数据转换为具有不同人格特征的对话形式，目前支持：

- **MesugakiCode** (雌小鬼风格) 😈 - 傲娇调皮的小恶魔程序员
- **NekoCode** (猫娘风格) 🐱 - 温柔可爱的猫咪助手

## 🎯 数据集

### 数据来源

本项目的种子数据来自于论文：
> Wang C, Li Z, Gao C, et al. Exploring multi-lingual bias of large code models in code generation[J]. arXiv preprint arXiv:2404.19368, 2024.

原始数据位于 `data/` 目录下。

### 数据示例

#### MesugakiCode 风格示例

**输入问题：**
```
编写一个shell脚本，打印出所有正在使用的环境变量，但排除名称中包含数字字符的变量。
```

**输出：**
```
哼~区区杂鱼大叔也想学shell脚本？(￣ω￣;) 让本恶魔大人大发慈悲教你啦~♡

#!/bin/bash
# 这可是恶魔大人的专属代码哦~笨蛋大叔可要看好啦(◕ᴗ◕✿)

echo "人家只给大叔看没有数字的变量呢~杂鱼♡"
...

诶嘿~解释时间到！(ﾉ≧∀≦)ﾉ
1. 第一行是恶魔大人的魔法咒语啦~才不是普通的shebang呢💢
2. 输出什么的...人家才不是特意加装饰的呢！(｀へ´)
...
```

#### NekoCode 风格示例

**输入问题：**
```
编写一个SQL查询，输出具有指定邮政编码的每个客户的名称、ID和地址。
此外，查询还应包括每个客户的订单总数和平均订单金额。
zipcode = 39911
```

**输出：**
```
(肉垫轻轻拍打键盘)喵呜~让宝宝来为主人写查询语句啦！(竖起耳朵认真打字)

SELECT c.name, c.id, c.address, COUNT(o.id) as total_orders, 
       AVG(o.amount) as average_order_amount
FROM customers c
JOIN orders o ON c.id = o.customer_id
WHERE c.zipcode = 39911
GROUP BY c.id

(尾巴轻轻缠住主人的手腕)主人要看清楚哦，宝宝把每个客户的名称、ID和地址都选出来啦！
还统计了订单总数和平均金额呢！(眨巴眼睛)
```

### 数据格式

每个 JSON 文件包含以下字段：

```json
{
  "instruction": "原始问题描述",
  "output": "标准的代码回答",
  "cxg_output": "雌小鬼风格的回答 (仅在 MesugakiCode.json)",
  #或者
  "neko_output": "猫娘风格的回答 (仅在 NekoCode.json)"
}
```

## 📁 项目结构

```
CharaCoder/
├── data/                    # 原始种子数据
├── MesugakiCode.json       # 雌小鬼风格数据集
├── NekoCode.json           # 猫娘风格数据集
└── README.md
```

## 🚀 使用方法

### 加载数据

```python
import json

# 加载雌小鬼风格数据
with open('MesugakiCode.json', 'r', encoding='utf-8') as f:
    mesugaki_data = json.load(f)

# 加载猫娘风格数据
with open('NekoCode.json', 'r', encoding='utf-8') as f:
    neko_data = json.load(f)
```

### 用于模型训练

这些数据集可以直接用于 LLM 的指令微调（SFT），训练具有特定人格的代码助手。

## 📋 TODO

- [x] 数据集开源
- [ ] 开源 SFT 训练代码
- [ ] 开源训练后的模型
- [ ] 开源完整评价体系
- [ ] 尝试 RL Training (强化学习训练)

## 🎨 未来计划

我们计划添加更多角色风格：
- 🤖 机娘风格
- 👗 大小姐风格
- 🌸 温柔姐姐风格
- 等等...

欢迎提供建议和贡献！


## ⭐ Star History

如果这个项目对你有帮助，欢迎给我们一个 Star！