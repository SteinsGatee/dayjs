<p><a href="https://github.com/iamkun/dayjs/pull/3461"><img src="fix.svg" width="816" alt="Before the fix February 29 turns into a valid March 1; after it, the date stays invalid"></a></p>

# Day.js: a date that does not exist stays invalid

[中文](README.md) · [Upstream repository](https://github.com/iamkun/dayjs) · [Upstream README](../README.md) · [PR #3461](https://github.com/iamkun/dayjs/pull/3461)

Day.js is a popular date library for the web. This is my fork, kept for one fix: strict parsing rejected February 29, 2023, but asking for the start of that month then returned a valid March 1.

- **Upstream status**: [#3461](https://github.com/iamkun/dayjs/pull/3461) submitted, waiting for a maintainer (2026-12-31)
- **What changed**: The [`customParseFormat`](../src/plugin/customParseFormat/index.js) plugin, 1 line of code plus 1 test · [See the diff](https://github.com/iamkun/dayjs/pull/3461/files)
- **Effect**: Pages that check a typed date in strict mode and then calculate with it
- **Tests**: All 58 of the plugin's tests pass. Of the full set of 795, 794 pass; the one daylight saving test that fails also fails on the original code

## Why it failed

There was no February 29 in 2023, so JavaScript rolls it over to March 1. Strict mode notices the difference and marks the date invalid, but the year, month and day had already been stored and still said March 1. Later calculations read those stored fields.

## Before and after

```js
const date = dayjs('2023-02-29', 'YYYY-MM-DD', true)
```

| | Before | After |
| :-- | :-- | :-- |
| `date.isValid()` | `false` | `false` |
| `date.startOf('month').isValid()` | `true` | `false` |
| `date.startOf('month').format('YYYY-MM-DD')` | `2023-03-01` | `Invalid Date` |
| `date.month()` | `2`, meaning March | `NaN` |

## The fix

Once a date is rejected, its fields are calculated again, so the old March 1 is gone.

```js
if (isStrict && date != this.format(format)) {
  this.$d = new Date('')
  this.init()
}
```

## Try it

You need Node.js.

```sh
git clone https://github.com/SteinsGatee/dayjs
cd dayjs
npm install --ignore-scripts
npx jest test/plugin/customParseFormat.test.js --coverage=false
```

## Branches in this fork

| Branch | Contents |
| :-- | :-- |
| `akuya` | The fix plus this page, shown by default |
| `fix-strict-invalid-fields` | The version sent upstream |
| `dev` | The original code |

## My fixes to other projects

| Project | Fix |
| :-- | :-- |
| [tqdm](https://github.com/SteinsGatee/tqdm) | The progress bar no longer crashes with `--write-bytes` |
| [ChatDev](https://github.com/SteinsGatee/ChatDev) | Tool call metadata survives saving and loading a conversation |
| [langchainjs](https://github.com/SteinsGatee/langchainjs) | Fixed-length lists no longer fail early while streaming |
| [voltagent](https://github.com/SteinsGatee/voltagent) | HTML comments no longer leak into the knowledge base |
| [Leaflet](https://github.com/SteinsGatee/Leaflet) | Labels no longer run off the map after a pan |

The code belongs to the authors of [iamkun/dayjs](https://github.com/iamkun/dayjs) and keeps its [original licence](../LICENSE). More of my work is on [my profile](https://github.com/SteinsGatee).
