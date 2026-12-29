---
name: classical_chinese_writing
description: Write true classical Chinese (not modern sentences with 之乎者也), with xungu-grade diction, period syntax, annotation and translation, for Xian's fictional classics.
---

# Classical Chinese Writing

Use when Xian asks for 文言/古文/经传原文, annotation, or translation of classical text. 核心流程 (2026-12-30 Xian): 给白话或故事梗概, 先用文言思维写文言, 再转译白话, 绝不白话压短. 必读: `references/wenyan-thinking-workflow.md` (九步流程+梗概扩写+完整示范), `references/mapping-baihua-wenyan.md` (白话→文言映射228条: 现代词140/句式30/心理外化18/表达对照40), `references/anti-patterns.md` (反例库14类28例). Research base: `references/research-zhuzi.md` (诸子20部, 62 sources), `references/research-xunci.md` (修辞训诂文献76条), `references/research-zhushi.md` (古诗文网等注释62条), `references/research-syntax-frequency.md` (句式分布/虚词频率/句长, 36条), `references/research-syntax-zhuzi-shiji-tangsong.md` (诸子/史记/唐宋古文句法与对话, 35条). Total 271 sources. 词汇表: `references/vocab-zhuzi.md` (老庄孙子论孟大学荀韩非墨管列吕氏春秋12部300条, 每部核心词25+标志句式5+虚词特点), `references/vocab-jingshiwen.md` (周易礼记黄帝内经心经净土三经孔子家语颜氏家训山海经左传诗经楚辞11节220条, 每节20词+句式4+文体). 释义自撰概括, 引文公版原典短句. 开源参谋与许可证: `references/open-source.md` (20项目核查; 公开仓只装MIT/Apache/Unicode与隔离CC BY-SA, NC/无许可/爬虫译注/现代词典不进仓). 频率数字带口径: 23虚词字占论语22.9%/孟子25.6%含实词用法为上限; 论语之613也532而343其270者219以211矣181; 9292句样本约10.2字/句, <10字约65.6%, >30字仅138句. 弱来源只作线索.

## Core diagnosis
Modern fake wenyan fails three ways: 实词无古义层级 (modern words shrunk to one character), 句法无上古骨架 (modern SVO + 也矣 suffix), 篇章无文体动作 (格言腔). Fix all three.

## 文言思维流程 (梗概/白话输入时必走, 详见 wenyan-thinking-workflow.md)
白话/梗概只是材料, 不是底稿. 顺序不可倒: 材料 → 文言思维成文 → 逐句训出白话译文.
1. 先想古人怎么记: 谁记、记给谁、记哪几笔、漏什么. 心理分析/背景解释/现代因果链先删, 只留可记之事.
2. 选声口, 意象先行: 一篇一主腔; 意象取身边物、须能变化、与处境同构, 理藏物象变化里.
3. 名物表+映射查表: 现代词句查 mapping-baihua-wenyan.md 换古词古句式, 心理外化为动作物象; 活用通假只用有据.
4. 段落骨架: 每段一个功能 (场景/人物/问答/转折/收束), 梗概拆场景人物物象问答收束五件扩写, 扩具体度阻力动作链, 不扩形容词解释.
5. 成文: 省略主语宾语, 虚词定气 (之乎也矣焉盖唯各司其职, 而散布), 句式轮换, 对话带动作礼数.
6. 转译: 文言定稿后逐句训出真白话, 不漏不重复原文. 写后过 anti-patterns.md 14类自查.

## Before writing
1. Pick ONE main 腔 per piece: 论语语录/孟子雄辩/庄子寓言/老子玄言/荀子学者文/韩非刻核/左传微言/史记纪传/诗骚/尚书诰命. No mixing famous lines without 文体理由 (引诗/引古语/论赞).
2. List: 名物表 (concrete things), 活用表, 通假表 (only with attested basis), 虚词路标, 排比骨架 (must be argument ladder, not adjectives), 对话动作.
3. Content edits only when Xian says form must not change; classical first, translation 训出 after, never vernacular-first back-translation. No modern first-person lyricism, no AI confession short sentences.

## Syntax rules
- 判断句: 者…也 / …也 / 之谓谓之是谓 / 曰. No modern copula 是 (是 = demonstrative).
- 被动: 于/为/见/为所. No 被.
- 倒装: 疑问/否定代词宾语前置 (吾谁欺, 不己知), 定语后置, 介宾后置.
- 省略主语宾语 where context shared; sentences too complete = not ancient.
- 互文, 排比作论证阶梯, 寓言先行道理后至, 对话称谓有礼数.
- 虚词分工: 之 (结构/代词/取消独立性), 乎/哉/与(欤)/邪疑问感叹, 也判断, 矣已然, 焉兼指, 夫发端, 盖推测, 唯/其/所/者/以/而/于/乃/则/故各司其职. Density by 腔, not every sentence.

## Diction rules
- 实词取古义: 走=跑, 去=离开, 窃=私下, 百姓=百官, 中国=中原诸侯, 曾/殊/少古义. One character, layered senses; reader needs 注 to fix reading — that is desired.
- 活用: 名作动/状, 形作动/名, 使动意动为动.
- 通假/古今字 only attested (说悦知智蚤早乡向辟避; 受授弟悌). No invented 通假.
- 名物具体: 箪食豆羹 not 灯塔明镜. Abstract nouns minimal; land in things, rites, seasons.
- 节奏: 四言二二与散句长短相间, 散中杂韵, 叠字摹状态 (栩栩然蘧蘧然).

## 句式多变 (2026-12-29 Xian 订正, 洪缘尽教训)
- xx而xx 不是禁句: 说理一句朗朗上口、通俗易懂处可用 (学而时习之, 青取之于蓝而青于蓝). 禁的是通篇链式推进: 一段里而字连环、每句同构. 洪缘尽初稿而171字/篇即病; 改后5字又过少. 参照量级: 论语而343/15929字约2.2%, 2000字篇约30-45个而为古人常态, 但须散布不同功能 (并列/顺承/转折/修饰/连动), 不得同段连用同一功能3次以上.
- 句式轮换表, 每段至少混3种: 判断 (者…也/…也), 反问 (乎/哉/岂/安/何), 否定 (不/未/莫/无/非), 省略主语宾语, 宾语前置, 排比阶梯, 对偶错落, 顶针, 分总/总分, 寓言叙事短句, 问答推进, 感叹, 祈使, 所字/者字结构, 以…为, 为…所, 之取消独立性. 庄子句群靠分总垒基顶针倒装截短调势; 史记长短错落骈散并用; 论语整散交错短句为主.
- 长句限度: 古汉语句长样本约10.2字/句, <10字占65.6%, >30字极少. 史记长句15-22字已称罕见. 写作上限: 单句 (句号内) 多数4-15字, 说理长句可至20字左右, 超25字须拆或有排比分总骨架撑住. 一口气而字链40字+ = 现代欧化长句, 不是古文.
- 短句也不是装逼格: 对话短促短语连排 (归去。何归。) 同样病. 长短相间: 紧张叙事短句如刃, 说理可稍长但拆成呼吸句群.

## 对话写法
- 问者有身份礼数, 答者因人异答 (论语), 设问把对方推进自认处境 (孟子), 寓言人物寄辞 (庄子). 对话带动作场景, 不纯格言对答.
- 哲言嵌在长短句群里, 一句说透可朗朗上口, 下句换句式. 太子/君主说话要有分量: 长句说理+短句断语, 不短促装深沉, 不而字链演讲稿.
- 称谓/自称合身份 (臣/寡人/吾/余/子/先生), 问答有来回推进, 不是一人独白拆成对白.

## 不自解篇名
传世经典不解释自己章节名. 禁: X者Y也拆字段, 三义合之谓之某, 世者世间也一世之人有一世之梦. 篇名义理藏进叙事/问答/物象, 读者自悟. 后人注疏可解题, 原文层不可.

## Annotation (Xian 订正版, 覆盖旧密度)
- 只注生僻字词: 每篇10-15个左右, 参差可. 不注常用虚词句式, 不每百字6-10条堆满.
- 双栏排布: 注释条目左半右半 (10条左5右5, 14条左7右7, 15条左8右7), 每条词+释义放一起同格, 不是词一栏释义一栏. 手机窄屏单栏.
- 注 format: 词目：此处义 (通假通X, 古今字古作). 重出不重复注. 释义不重复原文词充数.

## Translation
真白话逐句译, 训出 from classical. 每句都译, 不漏译, 不把原文词原样抄作译文, 无文言残留, 现代完整句. 补成分加括号或自然补足. 专名保留.

## Self-check
Count 是(copula)/被/modern connectives/abstract nouns = ~0. Count 而: 全篇量级参照论语2.2%, 查同段连环同功能. Count 单句长度: >25字逐句审. Count 句式种类/段 ≥3. Count 注释10-15生僻字双栏. 译文逐句对原文无漏无重复. 无自解篇名. Read aloud breath long-short. 一篇一篇做, Xian 查完点头再上线下一篇.
