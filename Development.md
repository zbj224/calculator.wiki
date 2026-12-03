# 开发与测试

## 环境

- 无构建步骤、无 npm 依赖
- 本地测试需要 Node.js（CI 使用 22 / 24）

## 目录结构

```text
index.html                     全部 HTML + CSS + JS
scripts/test-calculator.mjs    冒烟测试（Node vm + 最小 DOM 桩）
.github/workflows/ci.yml       测试流水线
.github/workflows/pages.yml    发布流水线
```

## 本地运行

直接用浏览器打开 `index.html`，或起一个静态服务器：

```bash
npx serve .
```

## 测试

```bash
node scripts/test-calculator.mjs
```

测试不启动浏览器：读取 `index.html` 里的内联 `<script>`，在 Node `vm` 中用最小 DOM 桩执行，然后模拟点击和键盘事件，断言显示区内容。当前 14 个用例。

## 键盘

| 按键 | 行为 |
| --- | --- |
| `0`-`9`、`.` | 输入数字 / 小数点 |
| `+` `-` `*` `/` | 运算符（`x` 等同乘号） |
| `Enter` / `=` | 求值 |
| `Backspace` | 退格 |
| `Esc` / `Delete` / `C` | 清空 |
| `%` | 百分比 |

## 新增一个按键

1. 在 `#keys` 里加 `<button data-action="...">`；
2. 在 `handle()` 的 `switch` 里加分支，状态统一走 `state` 和 `render()`；
3. 一元运算可复用 `unary(expression, transform)`，非有限结果会自动进入 `Error`；
4. 在 `scripts/test-calculator.mjs` 的 `cases` 里补行为用例；
5. 本地跑 `node scripts/test-calculator.mjs`。

## 提交与 PR

```bash
git switch -c feat/xxx
git commit -m "feat: ..."
git push -u origin feat/xxx
gh pr create --base main --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
```

CI 在 PR 和 push 到 `main` 时运行；PR 描述里写 `Fixes #<issue>` 可在合并时自动关闭 issue。
