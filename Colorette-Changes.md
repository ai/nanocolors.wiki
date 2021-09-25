This project was started as fork of [`colorette`](https://github.com/jorgebucaran/colorette) 2.0.2 because of API changes in `2.x` branch.

## API Changes

1. Colors support detection for top-level color functions (`colorette` later do the same).
2. Color functions was rewritten for [better loading performance](https://github.com/ai/nanocolors#benchmarks).
3. Color support detections added `--color` and `--no-color` arguments support for `chalk` compatibility.
4. Type safety fixes for disabled colors.
5. `*Bright` colors was removed for smaller package size. They have inconsistent support and rarely used.
6. Universal browser/Node.js project support.
8. `createColors` API changes.

## Maintaining Changes

1. Test project for old Node.js versions to be able to replace `chalk` in big projects.
2. Tests for [compatibility between ESM and CJS versions](https://github.com/ai/nanocolors/blob/main/test/cjs.test.js) and various tests for [color support detection](https://github.com/ai/nanocolors/tree/main/test/environments).
3. Build scripts was replaced to manually created ESM/CJS dual package for smaller package size.
4. Project is promoting as a replacement for chalk. In contrast, `colorette` [does not promote itself](https://twitter.com/jorgebucaran/status/1441763119202660352) as a `chalk` replacement.