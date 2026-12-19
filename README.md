# 明月秋青脚本 A5.5.0（个人自托管备份）

> 本仓库不是原作者发布页。脚本由原作者 **sillytavner-jpg** 创作和维护，所有署名与权利归原作者所有。仓库中的 `index.js` 是原样副本，`index.cap500.js` 是个人自用的测试修改版，均不代表原作者，也并非本人原创。

## 来源

- 原作者仓库：[sillytavner-jpg/zhino-script](https://github.com/sillytavner-jpg/zhino-script)
- 上游版本：`v5.5.0`（秋青 A5.5.0）
- 上游原文件：`dist/index.js`
- 上游原始导入地址：`https://cdn.jsdelivr.net/gh/sillytavner-jpg/zhino-script@v5.5.0/dist/index.js`

## 本仓库内容

- `index.js`：上游 `dist/index.js` 的原样副本，未修改。文件大小 2,017,677 字节。
- 原版 SHA-256：`af77f9893161b0d1d2ca03d531f29a759cfbb1edadf0236b54fd61c1f5f910e3`

### 个人测试修改版 `index.cap500.js`

- 仅在大总结注入时，最多保留时间线中最近的 500 条事件，不再全量注入更早的条目。
- 保留的条目原样输出，不截断文字；不删除已保存的时间线数据，不修改角色记忆的召回逻辑。
- 原版 `index.js` 保持不变，可随时回退。
- 文件大小：2,017,779 字节。
- 修改版 SHA-256：`d11956ae64bc18c2d0f206640cc6de6f200447569dd04dd5d96d6ef42a8459ba`

## 说明

本仓库只用于个人备份和测试，不发布 Release。原作者停更后，为防上游仓库未来无法访问而保留此备份。脚本运行时仍会加载其原本使用的公共 CDN 依赖。原作者如恢复更新，请以原作者仓库为准。
