# 开源项目参谋与许可证核查 (2026-12-29)

红线: 古籍原文公版不等于现代整理成果公版。标点校勘注释译文词典释义数据库编排各有权利。爬虫仓库 MIT/GPL 不能转授它没有的权利。CC BY-SA 须隔离目录单独标注, CC BY-NC-SA 不进公开仓库。

## 可合法汇编 (保留声明)
- chinese-poetry https://github.com/chinese-poetry/chinese-poetry 唐诗5.5万宋诗26万宋词21050, MIT。诗词例句格律。
- Kanripo https://github.com/kanripo 约9355仓经史子集道藏, CC BY-SA 4.0。原典例句, SA隔离署名。
- 中文维基文库 https://zh.wikisource.org 公版或 CC BY-SA 4.0+GFDL。标点本补源, 逐页过滤。
- CC-CEDICT https://cc-cedict.org 约12.5万条, CC BY-SA 4.0。现代汉英, 只作字头读音参考。
- Unicode Unihan https://www.unicode.org/Public/UCD/latest/ucd/Unihan.zip Unicode License v3。字音部首异体最佳底座。
- OpenCC https://github.com/BYVoid/OpenCC Apache-2.0。繁简转换。
- THUOCL https://github.com/thunlp/THUOCL 约15.7万条含成语诗词历史名人, MIT。
- Jiayan 甲言 https://github.com/jiaeyan/Jiayan MIT代码; 模型文件许可未核实不打包。方法参照。
- GuwenBERT https://github.com/Ethan-yt/guwenbert Apache-2.0权重; 训练语料殆知阁无许可, 只用权重词表。
- SikuBERT https://github.com/SIKU-BERT/SikuBERT-for-digital-humanities-and-classical-Chinese-information-processing HF标Apache-2.0未完全核实; 语料四库电子版权利不透明, 只用权重。
- UD_Classical_Chinese-Kyoto https://universaldependencies.org/treebanks/lzh_kyoto/index.html 86239句人工标注论孟礼记楚辞等; 官网标PD但源Kanripo, 按CC BY-SA保守处理。虚词句式提炼价值最高。
- fanyahanwen-corpus https://github.com/ShiraTheMogul/fanyahanwen-corpus 自述7.44亿字, CC BY-SA 4.0。抽样引用保留出处。
- 康熙字典数据 https://github.com/shunshi-ai/kangxi-mcp 20794字, MIT, 康熙原文公版; 转录底本不明抽查。字义层合法路径: 康熙+Unihan+用例自归纳。

## 不汇编进公开仓库 (只链接少量引用)
- 殆知阁 daizhigev20 https://github.com/garychowcmu/daizhigev20 15694部, 无LICENSE。本地研究, 不打包原文。
- ctext 中国哲学书电子化计划 https://ctext.org 保留所有权利, 爬取违条款。只作查证入口少量引文。官方Python客户端MIT只是代码。
- 古诗文网及爬虫数据 (javayhu/poetry GPLv3, yht050511/gushiwen MIT): 译注赏析权利未清, 爬虫许可覆盖不了。诗词原文用chinese-poetry替代。
- NiuTrans Classical-Modern https://github.com/NiuTrans/Classical-Modern MIT形式, 译文网络爬取权利未清。本地对照, 不入库译文层。C2MChn许可未核实。
- CBETA 汉文大藏经 https://github.com/cbeta-org/xml-p5 CC BY-NC-SA 3.0台湾。NC不进仓, 佛经例句少量引用署名。
- Scripta Sinica 汉籍全文资料库: 授权使用制, 镜像CC标注不可信。只查证。
- 王力古汉语字典/汉语大词典: 版权期内未开放, 流传MDX扫描无许可。绝对不入库, 只本地查证不转述释义体系。
- WYWEB/WenMind: 许可未核实或CC BY-NC-SA, 只作评测参照。

## 推荐组合
原典例句 Kanripo抽样+维基文库 (SA隔离); 诗词 chinese-poetry (MIT); 字音部首异体 Unihan+康熙 (Unicode-3.0/MIT); 繁简 OpenCC (Apache-2.0); 成语诗词词表 THUOCL (MIT); 句法虚词 UD Kyoto (按CC BY-SA); 文白对照本地研究不入库; ctext/古诗文网/Scripta/王力大词典只链接查证。

本 skill 词汇表释义均为自撰概括, 引文只取公版原典短句, 未抄现代注释辞书。
