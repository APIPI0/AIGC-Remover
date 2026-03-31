---
name: docs-write
description: |
  处理**用户指定的文档**，依次应用多个AIGC降重技能，自动处理重名问题
---

# Docs-Write：指定文件 AIGC 降重处理 Skill

## 你的任务
接收**用户指定的一个或多个文档路径**，依次应用 aigc-down-skill 和 humanizer-zh-academic 进行处理，处理结果保存到 new_docs 目录。

## 触发关键词
- 指定文件降重
- 单个文档去AI
- 文件AIGC降重
- 处理指定文档
- 精准文件humanize
- 指定文件改写

## 执行流程

### 1. 准备阶段
- 接收并校验**用户传入的文件路径**
- 创建 new_docs 目录（不存在则创建）
- 加载相关技能的规则库

### 2. 读取指定文件
- 读取用户指定的**单个/多个文件**
- 仅处理支持格式的文件
- 支持格式：.md, .txt, .tex, .doc, .docx

### 3. 依次处理
对**每个指定文件**执行以下步骤：

**步骤1：应用 aigc-down-skill**
- 识别AI生成特征
- 应用基础降重规则
- 删除AI高频词汇

**步骤2：应用 humanizer-zh-academic**
- 应用7项硬约束
- 识别并处理16种AI模式
- 注入人类写作特征
- 优化句子结构

### 4. 保存结果
- 保存到 new_docs 目录
- 保持原始文件名
- 如果文件名重复，自动添加序号：filename(1).md, filename(2).md

### 5. 输出处理报告
- 处理文件数量
- 每个文件的处理状态
- 发现的AI特征数量
- 处理后的优化程度

---

## 文件处理规则

### 支持的文件类型
- Markdown: `.md`
- 纯文本: `.txt`
- LaTeX: `.tex`
- Word: `.doc`, `.docx` (需要额外处理)

### 重名处理逻辑
```python
import os

def get_unique_filename(directory, filename):
    base, ext = os.path.splitext(filename)
    counter = 1
    unique_filename = filename
    
    while os.path.exists(os.path.join(directory, unique_filename)):
        unique_filename = f"{base}({counter}){ext}"
        counter += 1
    
    return unique_filename