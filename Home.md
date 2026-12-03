# 计算器

一个零依赖的单文件网页计算器：打开 `index.html` 就能用，不需要构建，也没有后端。

**在线演示：** https://zbj224.github.io/calculator/

## 功能

- 四则运算、连续运算，重复按 `=` 复用上一次运算
- 平方根 `√`、平方 `x²`、倒数 `1/x`、`ANS` 取回上次结果
- 百分比、正负号、退格、清空
- 浮点误差修正（`0.1 + 0.2 = 0.3`）
- 大数/小数自动切换科学计数法
- 除以 0 显示 `Error`
- 完整键盘支持

## 快速开始

```bash
git clone https://github.com/zbj224/calculator.git
cd calculator
# 直接双击 index.html，或
npx serve .
```

## 文档

- [开发与测试](Development)
- [部署与发布](Deployment)

## 相关链接

- [源码仓库](https://github.com/zbj224/calculator)
- [Issues](https://github.com/zbj224/calculator/issues)
- [CI 运行记录](https://github.com/zbj224/calculator/actions)
