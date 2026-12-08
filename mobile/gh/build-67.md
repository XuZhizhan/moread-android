# build-67 · 包内前端 ac00629e

2026-12-09。这一包只修一件事：**缩写被当成变形词，白走了合成音**。

> build-66 及更早：点 `isn't`、`don't`、`won't`、`it's`、`we're` 一律是合成音，
> 而词典里明明有它们自己的真人录音。

## 为什么

`isn't`、`don't`、`won't` 这一批在 LDOCE 里是**独立词条**，录音就是它自己那份
（`isn_t.mp3`、`don_t.mp3`、`weir.mp3`…），不是借原形的。

但 2026-12-08 那条「变形词不借原形录音」的规则把它们一起误判了：`lemmaOf("isn't")`
返回 `is`，于是丢掉词条音源，改成按 `isn't` 去发音包里找 —— 而包里文件名是 `isn_t`
（撇号变下划线），**永远对不上**，最后落到合成音。

现在含撇号的词不再参与变形判定。

## 这一包带来什么

**17 个高频缩写恢复真人录音：**

`isn't` `don't` `won't` `didn't` `aren't` `wasn't` `hadn't` `doesn't` `hasn't`
`haven't` `can't` `it's` `he's` `we're` `they've` `I'll` `let's`

- [ ] 点 `isn't` / `don't` / `won't` → 真人录音，不是合成音
- [ ] 点 `it's` / `he's` / `we're` / `I'll` / `let's` → 真人录音
- [ ] 点 `doesn't` / `hasn't` / `haven't` / `can't` → 真人录音

**没有被改错的两类：**

- [ ] 点 `dog's` / `children's` / `John's` → 仍是合成音（词典没有这些词条，读音不受影响）
- [ ] 点 `books` / `bigger` / `feet` → 仍是合成音（规则变形，包里本来就没有它们的录音）

**上一包的行为要回归检查：**

- [ ] 点 `went` → 听到 went（不是 go）
- [ ] 点 `children` → 听到 children（不是 child）
- [ ] 点 `better` → 听到 better（不是 good）
- [ ] 问 AI 通道点 `was` → 听到 was（不是 be）

## 包内前端与线上一致

`app.ac00629e.js` · `cloud.aa30607c.js` · 版本 `079250d7` —— 与当前线上 `index.html` 引用一致。

## 壳未改动

`mobile/scripts/*`、`android-patches/*` 这一版没有任何改动，只推说明文件触发构建。
build-64 加的抓取重试（3 次 / 20 秒超时 / 底层错误码入日志）已在仓库里。

设备私钥仍在 WebCrypto（未切 Android Keystore），暗色主题仍未做。

## 已知

火山语音账号在 2026-12-09 01:31 前后出现过一次 `resource not granted`（403），
线上合成全线不可用；01:40 复查已恢复。云函数在火山瞬时失败时直接返回 502、
**没有重试** —— 那一瞬间读者点长尾词会没声。这是待办，不在本包范围内。
