<p><a href="https://github.com/iamkun/dayjs/pull/3461"><img src="fix.svg" width="816" alt="修复前 2 月 29 日换算后变成有效的 3 月 1 日，修复后仍然无效"></a></p>

# Day.js：不存在的日期，不会再变成有效日期

[English](README.en.md) · [上游仓库](https://github.com/iamkun/dayjs) · [上游说明](../README.md) · [PR #3461](https://github.com/iamkun/dayjs/pull/3461)

> Day.js is a popular date library for the web. This is my fork, kept for one fix: strict parsing rejected February 29, 2023, but asking for the start of that month then returned a valid March 1.

Day.js 是网页里常用的日期工具。这是我的分支，只为修一个问题：严格模式已经判定 2023 年 2 月 29 日无效，再取一次月初，却得到有效的 3 月 1 日。

- **上游状态**：[#3461](https://github.com/iamkun/dayjs/pull/3461) 已提交，等维护者查看（2026-12-31）
- **改了哪里**：[`customParseFormat`](../src/plugin/customParseFormat/index.js) 插件，改了 1 行代码，另加 1 项测试 · [看差异](https://github.com/iamkun/dayjs/pull/3461/files)
- **影响**：用严格模式检查用户填写的日期，再接着换算的页面
- **测试**：这个插件的 58 项测试全部通过。全套 795 项通过 794 项，剩下 1 项夏令时测试在上游原版上同样失败

## 为什么会出错

2023 年没有 2 月 29 日，JavaScript 会自动顺延成 3 月 1 日。严格模式发现前后不一致，就把日期改成无效，但年、月、日这些字段在之前已经存好，留的还是 3 月 1 日。之后的换算读的正是这些字段。

## 修复前后

```js
const date = dayjs('2023-02-29', 'YYYY-MM-DD', true)
```

| | 修复前 | 修复后 |
| :-- | :-- | :-- |
| `date.isValid()` | `false` | `false` |
| `date.startOf('month').isValid()` | `true` | `false` |
| `date.startOf('month').format('YYYY-MM-DD')` | `2023-03-01` | `Invalid Date` |
| `date.month()` | `2`，也就是 3 月 | `NaN` |

## 怎么改的

判定无效后，把字段重新算一遍，旧的 3 月 1 日就不会留下来。

```js
if (isStrict && date != this.format(format)) {
  this.$d = new Date('')
  this.init()
}
```

## 自己试一下

需要 Node.js。

```sh
git clone https://github.com/SteinsGatee/dayjs
cd dayjs
npm install --ignore-scripts
npx jest test/plugin/customParseFormat.test.js --coverage=false
```

## 这个仓库的分支

| 分支 | 内容 |
| :-- | :-- |
| `akuya` | 修复加上这页说明，默认显示 |
| `fix-strict-invalid-fields` | 提交给上游的版本 |
| `dev` | 上游原版 |

## 我给其他项目的修复

| 项目 | 修复 |
| :-- | :-- |
| [tqdm](https://github.com/SteinsGatee/tqdm) | 用 `--write-bytes` 输出字节时，进度条不再报错 |
| [ChatDev](https://github.com/SteinsGatee/ChatDev) | 对话保存再读取，工具调用的附加信息不再丢失 |
| [langchainjs](https://github.com/SteinsGatee/langchainjs) | 固定长度的列表，流式输出时不再提前报错 |
| [voltagent](https://github.com/SteinsGatee/voltagent) | 网页注释里的内容不再混进知识库 |
| [Leaflet](https://github.com/SteinsGatee/Leaflet) | 拖动地图后，标签不再伸到画面外 |

代码版权归 [iamkun/dayjs](https://github.com/iamkun/dayjs) 的作者所有，按[原许可证](../LICENSE)发布。更多我做的东西在[我的主页](https://github.com/SteinsGatee)。
