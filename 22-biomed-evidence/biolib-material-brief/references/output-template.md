# Biolib Material Brief Output Template

Return JSON:

```json
{
  "brief": "不少于500字的中文全文概括，说明文章完整讲了什么、主线、关键事实、关键数字、制度安排、研究方法或案例结论，并帮助读者判断这份材料是否值得继续读、可用于什么分析、不能推出什么。",
  "importantSections": [
    "5-8条重要段落或核心论点。每条80-160字，说明原文哪一部分重要，以及为什么重要。"
  ],
  "keyQuotes": [
    {
      "quote": "来自原文的连续摘录，必须是一句或相邻两句，不能改写，不能只摘短语或标题。",
      "section": "原文章节名、页码、段落位置或可定位描述。",
      "whyQuote": "说明这段原文支撑什么判断，为什么值得引用。"
    }
  ],
  "biomedicalSignificance": "不少于250字，具体说明该文对生物医学研究、临床转化、药械监管、支付准入、公共卫生、健康数据或产业组织的意义。",
  "tags": ["4-8个主题词"]
}
```

## Good Quote

```json
{
  "quote": "以提高人民健康水平为核心，以体制机制改革创新为动力，以普及健康生活、优化健康服务、完善健康保障、建设健康环境、发展健康产业为重点",
  "section": "第一篇 总体战略 / 第一章 指导思想",
  "whyQuote": "这段原文直接概括了文件的目标、政策工具和五个重点领域，适合支撑全文主线判断。"
}
```

## Bad Quote

```json
{
  "quote": "预防为主",
  "section": "战略主题",
  "whyQuote": "太短，只是关键词，不是可独立引用的原文段落。"
}
```

## Brief Checklist

- Does `brief` summarize the full document rather than the source type?
- Can a reader quickly decide what the material says, whether it is worth reading, what analysis it can inform, and what should not be inferred from it?
- Does the brief work as a decision aid rather than an archive card?
- Do `importantSections` tell the reader which parts to read first?
- Are all `keyQuotes.quote` values copied from the source text exactly?
- Does `biomedicalSignificance` mention concrete biomedical implications?
- Is there no filing language such as "适合作为" or "可支撑"?
- Does the brief avoid low-value publication metadata such as file size, page count, ISBN, language list, download labels, cookie text, and captured timestamps unless those details affect interpretation?
- For publication-page snapshots, does the brief lead with the method, policy logic, evidence framework, or biomedical relevance rather than page metadata?
