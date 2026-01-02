# SuperWriter Skill - 公众号爆款文章写作工作流

这是一个专为新媒体爆款文章写作设计的 Claude Skill，采用四阶段工作流确保文章质量和传播效果。

## 🎯 核心能力

- **需求分析**：深挖受众痛点，确定爆款元素
- **内容生成**：口语化表达 + 数据对比 + 技术细节
- **质量审查**：技术准确性 + 风险提示 + 可读性优化
- **整合输出**：行动号召 + 资源链接 + 最终排版

## 📋 工作流阶段

### 阶段1：需求分析
- 分析目标受众痛点
- 确定爆款元素（数字反差标题、痛点+解决方案结构）
- 输出大纲框架：Hook → Problem → Solution → CTA

### 阶段2：内容生成
- 根据大纲生成正文
- 口语化表达 + 数据对比 + 技术细节
- 模块化章节（每章节聚焦单一主题）

### 阶段3：质量审查
- 检查技术准确性
- 验证风险提示
- 优化可读性（每段 ≤3 句，添加小标题分隔）

### 阶段4：整合输出
- 插入行动号召
- 添加资源链接
- 生成最终 Markdown 格式文档

## 📁 目录结构

```
SuperWriter Skill/
├── README.md
├── skill.json               # Skill 主配置
├── intents/                 # Intent 定义
│   ├── analyze_audience.json
│   ├── generate_outline.json
│   ├── write_content.json
│   ├── review_quality.json
│   └── finalize_article.json
├── scripts/                 # 执行脚本
├── templates/               # 文章模板
│   ├── hook_templates.md
│   ├── title_formulas.md
│   └── cta_templates.md
├── workflows/               # 工作流配置
│   └── full_article_workflow.json
└── docs/                    # 文档
    └── usage_guide.md
```

## 🚀 快速开始

```
请执行 SuperWriter 工作流，参数：
- topic: "AI 编程工具降本增效实战"
- target_audience: "技术从业者、独立开发者"
- tone: "口语化、接地气"
- word_count: 2000
```

## ✨ 爆款元素

| 元素 | 示例 |
|------|------|
| 数字反差标题 | "3小时省47%成本" |
| 痛点深化 | "老金我测了一周，愣是没触发过" |
| 数据对比 | "全用Opus成本$0.175，组合仅$0.056" |
| 行动号召 | "这个周末就开始！" |
