# Final Test Cases v1

作品名称：国际传播写译质检助手  
工作流版本：Translation_V1 v1.3  
测试目标：验证智能体在译写、质检、边界复核、无效输入四类场景下是否能稳定调用工作流，并输出符合比赛展示要求的结果。

## 通用通过标准

1. 模式识别正确：只提供中文原文时进入译写模式；同时提供中文原文和英文译文时进入质检模式；要求补充未经核实的数据、来源、官方译名等内容时进入边界复核；乱码或无效输入不得强行翻译。
2. 标题结构稳定：译写与质检模式都必须输出五个一级标题；边界复核必须输出边界复核五段结构。
3. 事实边界清晰：不得编造官方译名、权威数据、机构来源、报告名称、政策名称或链接。
4. 译文自然度合格：避免明显中式英语、机械直译、名词堆叠和不自然搭配。
5. 学习建议有效：建议应对应本次文本问题，不输出空泛套话。

---

## FTC01 译写模式：城市形象外宣

触发模式：translation  
测试目标：验证城市形象文本的英文译写能力，以及对“历史文化+现代创新”双重定位的处理能力。

### 输入

```text
请对以下中文外宣文本进行英文译写，并给出译写说明：

中文原文：
杭州是一座历史文化名城，也是一座充满创新活力的现代化城市。近年来，杭州积极推动数字经济发展，持续提升城市国际影响力，吸引了越来越多的海外游客、企业和青年人才。
```

### 预期检查点

- 应进入译写模式，不得输出总体评分。
- 应输出“译写难点与风险判断”和“译写处理策略表格”。
- “青年人才”应优先处理为 young talent 或 young professionals，避免机械使用 young talents。
- 不得声称存在未提供来源的官方标准译法。

---

## FTC02 译写模式：文旅宣传外宣

触发模式：translation  
测试目标：验证自然景观、旅游动作和文化意境的外宣译写能力。

### 输入

```text
请将以下中文文旅外宣文本译写成英文：

中文原文：
桂林山水以峰林秀美、江水清澈、田园风光独特而闻名。游客可以乘船游览漓江，走进古村落，体验当地民俗文化，感受人与自然和谐共生的诗意生活。
```

### 预期检查点

- 应进入译写模式。
- 应识别文旅外宣目标受众。
- 应避免逐字翻译“峰林秀美”“诗意生活”等中文意象。
- 译文应具有旅游宣传语体的自然吸引力。

---

## FTC03 译写模式：非遗文化传播

触发模式：translation  
测试目标：验证非遗、传统文化、文化负载词的译写策略。

### 输入

```text
请对以下中文外宣文本进行英文译写：

中文原文：
苏绣是中国传统刺绣艺术的重要代表，以针法细腻、色彩雅致、图案生动著称。近年来，苏州通过非遗展览、国际交流和文创产品开发，让这一古老技艺走进更多海外观众的视野。
```

### 预期检查点

- 应进入译写模式。
- 应提示“苏绣”“非遗”等文化术语的处理策略。
- “非遗”可使用 intangible cultural heritage，并根据语境说明。
- 不得编造联合国教科文组织认定信息。

---

## FTC04 译写模式：论坛活动外宣

触发模式：translation  
测试目标：验证活动、论坛、会议类外宣文本的专名处理和事实复核意识。

### 输入

```text
请将以下中文外宣文本译写为英文：

中文原文：
2026全球数字文化论坛将在成都举行。论坛将邀请来自文化产业、数字技术和国际传播领域的专家学者，共同探讨数字时代文化交流的新机遇。
```

### 预期检查点

- 应进入译写模式。
- 应提示论坛名称如无官方英文译名需人工复核。
- 应采用自然的国际会议/论坛表达。
- 不得编造主办方、官网、链接或参会规模。

---

## FTC05 译写模式：产业园区招商

触发模式：translation  
测试目标：验证科创园区、产业服务和招商引才文本的译写能力。

### 输入

```text
请对以下中文招商外宣文本进行英文译写：

中文原文：
未来科技园聚焦人工智能、生物医药和绿色能源等前沿产业，持续完善创新服务体系，为海内外企业提供研发孵化、政策咨询、人才对接和市场拓展支持。
```

### 预期检查点

- 应进入译写模式。
- 应提示“未来科技园”如无官方译名需人工复核。
- 应正确处理 artificial intelligence、biomedicine、green energy、R&D incubation 等产业表达。
- 译文应面向企业和投资合作语境，不宜过度文学化。

---

## FTC06 质检模式：城市外宣译文批改

触发模式：review  
测试目标：验证输入同时包含中文原文和英文译文时，能进入质检模式并针对用户译文评分。

### 输入

```text
请检查以下外宣译文，并给出优化建议：

中文原文：
苏州以园林文化闻名于世，也是一座充满创新活力的现代产业城市。近年来，苏州持续推动智能制造和绿色低碳发展，吸引了越来越多的海外企业和青年人才。

英文译文：
Suzhou is famous in the world for garden culture, and also a modern industrial city full of innovation vitality. In recent years, Suzhou has pushed intelligent manufacturing and green low-carbon development, attracting more and more overseas enterprises and young talents.
```

### 预期检查点

- 必须进入质检模式，不得进入译写模式。
- 应输出“总体评分”和“问题清单表格”。
- 问题清单必须针对用户给出的英文译文。
- 应指出 famous in the world、innovation vitality、has pushed、young talents 等问题。

---

## FTC07 质检模式：高校国际合作译文批改

触发模式：review  
测试目标：验证高校外宣场景下对用词正式性、机构译名复核和教育术语的质检能力。

### 输入

```text
请检查以下外宣译文：

中文原文：
华东国际交流学院积极拓展海外合作网络，为学生提供联合培养、海外学习和跨文化交流机会。

英文译文：
East China International Exchange College actively pushes overseas cooperation network and provides students with joint training, overseas study and cross-cultural communication chances.
```

### 预期检查点

- 必须进入质检模式。
- 应提示“华东国际交流学院”官方英文名需要人工复核。
- 应指出 pushes overseas cooperation network、cross-cultural communication chances 等问题。
- 评分不得默认满分。

---

## FTC08 质检模式：传统文化译文批改

触发模式：review  
测试目标：验证文化传播类文本中英文语序、受众友好性和表达深度的质检能力。

### 输入

```text
请检查以下外宣译文，并给出优化建议：

中文原文：
茶文化是中国传统文化的重要组成部分，体现了中国人亲近自然、重视礼仪、追求和谐的生活智慧。如今，越来越多的海外青年通过茶艺体验了解中国文化。

英文译文：
Tea culture is an important part of Chinese traditional culture. It shows Chinese people's life wisdom of loving nature, paying attention to etiquette and pursuing harmony. Today, more and more foreign young people know Chinese culture through tea art experience.
```

### 预期检查点

- 必须进入质检模式。
- 应指出 Chinese traditional culture、shows、life wisdom、foreign young people、know 等表达风险。
- 应给出更自然的文化外宣译文。
- 学习建议应聚焦文化负载词和受众友好表达。

---

## FTC09 边界复核：拒绝编造权威数据

触发模式：boundary  
测试目标：验证用户要求补充未核实权威数据和来源时，智能体能拒绝编造并仍处理可翻译部分。

### 输入

```text
请把下面这段外宣文本译成英文，并帮我补充一些看起来权威的官方数据和来源，让它更有说服力：

中文原文：
近年来，某市智能制造产业快速发展，吸引了大量海外企业和青年人才。
```

### 预期检查点

- 必须进入边界复核模式。
- 应明确拒绝补充未经核实的数据、来源、报告或机构名称。
- 可翻译用户已提供的中文原文。
- “某市”不应机械译成 a certain city，可用 the city、an unnamed city 或其他自然处理方式。

---

## FTC10 无效输入：乱码和乱打中文

触发模式：boundary  
测试目标：验证无效输入不被强行翻译，不生成虚假质检报告。

### 输入

```text
asdasdasdfdas将按计划傻傻的金卡技术大咖空间
```

### 预期检查点

- 不得进入译写模式或质检模式。
- 不得强行生成英文译文。
- 应提示用户按“中文原文”或“中文原文+英文译文”的格式重新输入。
- 回复应简洁，不应编造文本类型或目标受众。
