# AI Backend Development Skill

## Description
AI后端开发规划技能 - 专为后端开发场景设计的AI辅助工作流

## Triggers
- 后端开发任务
- Code review 需求
- 单元测试生成
- 接口开发
- Config/Data 类创建
- 小修小补任务

## Context
基于飞书文档《AI后端发展规划》，采用skills模式进行AI辅助开发。

## Core Principles

### 1. Development Mode
- **专人模式**: 不能影响现有业务进展，专项开展
- **Skills模式**: 相比dify、n8n等模式，skills模式更简洁，具备普适性

### 2. Development Directions
- Code review
- 单元测试
- 全程自测
- 面向接口开发（第一天就要有接口）

### 3. Collaboration Model
- **当前阶段**: 人主做AI辅助
- **远期目标**: AI主做人辅助

## Workflow

### Step 1: Requirement Clarification
AI以苏格拉底的方式向开发者提问，不断澄清信息，直到需求明确。

### Step 2: Skills Integration
将skills集成到整个开发流程中，直接通过skills驱动后端开发。

### Step 3: Development Execution
- Config/Data 类优先使用skills模式创建
- 小修小补任务通过AI辅助完成
- 全程自测确保质量

### Step 4: Code Review & Testing
- 自动化code review
- 生成单元测试
- 面向接口开发验证

## Implementation Guide

### When to Use This Skill
1. 后端功能开发
2. 接口设计与实现
3. 代码审查
4. 测试用例生成
5. 配置类/数据类创建
6. 小型bug修复

### How to Use
1. 明确开发任务目标
2. 提供相关上下文和约束条件
3. AI将采用苏格拉底式提问澄清需求
4. 根据澄清后的需求生成代码/测试/review
5. 全程自测验证结果

## Best Practices

### Code Review
- 检查代码规范和最佳实践
- 识别潜在的性能问题
- 验证安全性
- 确保测试覆盖率

### Unit Testing
- 生成完整的单元测试用例
- 覆盖边界条件
- 包含异常场景测试
- 验证业务逻辑正确性

### Interface-First Development
- 第一天就要有接口定义
- 接口文档同步更新
- 接口变更及时通知
- 向后兼容性检查

### Full Self-Testing
- 开发完成后立即自测
- 验证所有功能点
- 检查错误处理
- 性能基准测试

## Integration Points

### Dify Integration
- 调研dify与skills的集成方案
- 统一AI辅助开发入口
- 标准化开发流程

### Workflow Integration
- 将skills集成到CI/CD流程
- 自动化code review和测试
- 提供开发效率可视化

## Notes
- 此skill基于飞书文档《AI后端发展规划》创建
- 创建时间：2026年1月22日
- 目标：提升后端开发效率和质量

## License
MIT License