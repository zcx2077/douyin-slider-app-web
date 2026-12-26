# 抖音滑块 App / Web 双端（纯算 + 补环境）

> App 端与 Web 端滑块都走纯算 + 补环境路线：还原取题、参数签名、环境校验与提交协议，用纯 Python 生成校验数据并补齐环境字段；不依赖真机、浏览器或 JS 引擎。

**关键词 / Keywords**：`抖音滑块` · `Douyin slider` · `BdTuring` · `rmc-captcha` · `captchaBody` · `补环境` · `纯算` · `环境校验` · `签名` · `滑动验证码` · `H5 滑块` · `pure Python` · `pure protocol` · `environment patching`

## 如果你正在遇到这些问题

- 滑块取题能拿到图片，但提交校验一直返回 5014 / VerifyErr
- 请求参数、签名对不上，不知道缺了哪个字段
- 环境字段缺失或与 App / 浏览器版本不一致（设备信息、UA、页面环境等）
- 换了 `tags_version` 或 SDK 版本后，字段结构和环境参数对不上
- 分不清是签名错误、环境校验失败、验证频繁还是超时
- 想脱离浏览器 / 真机环境，用纯 Python 走通滑块链路

## 做了什么

### App 端：纯算 + 补环境

- 还原 App 滑块从取题、距离识别到校验提交的协议链路，用纯 Python 构造请求与校验载荷。
- 补齐 App 端运行环境：设备信息、请求头、签名相关参数与上下文状态，保证协议层与环境层一致。
- 处理滑块行为参数与提交字段的生成，全程纯 Python 构造，不依赖真机、浏览器或 JS 引擎。
- 区分过「签名 / 参数错误」「环境校验失败」「验证频繁」「超时 / 只换图」等不同返回形态。
- 在字节系 App 的 BdTuring 滑块链路上验证通过。

### Web 端：纯算 + 补环境

- 走通 H5 `rmc-captcha` 的 `captcha/get` 取题 → 本地距离识别 → 按当前版本构造 `captchaBody` → `captcha/verify` 的纯协议链路。
- 补齐浏览器环境画像（UA、页面环境、版本字段、`tags_version` 等），并处理会话 cookie / 参数一致性。
- 对齐过 1.0.0.759 / 1.0.0.965 的字段结构与版本差异，实测返回 `验证通过`。
- 排查过环境不一致、参数缺失导致的 5014 / VerifyErr，不依赖浏览器执行。

## 已知边界

- 滑块版本迭代会改环境字段和签名结构，需要按版本做差分。
- App 端环境字段与设备 / 系统版本强相关，换环境需要重新对齐。
- 高频请求会触发验证频繁 / 频控，单次失败后不要连刷。
- 这里只记录思路与指标，不公开核心实现代码、密钥和可直接复用的成品。

## 相关专题

- [Imperva reese84 纯算](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager 纯算](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest 纯协议与识别](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [网易易盾验证码纯协议与识别](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [京东拼图滑块 PC / M 端](https://github.com/zcx2077/jd-slider-pc-mobile)
- [腾讯验证码纯协议与点选识别](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [抖音七神纯算](https://github.com/zcx2077/douyin-qishen-pure-python)
- [TikTok 滑块 App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [航空航司爬虫](https://github.com/zcx2077/airline-flight-data-crawler)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：BdTuring / rmc-captcha 协议链路、补环境字段对齐、签名与参数排查、版本差异、失败码分析
- 不公开：核心实现代码、密钥、环境样本、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Both App and Web Douyin slider flows use pure protocol + environment patching: restore challenge fetching, parameter signing, environment checks, and submission, then generate validation data and fill in environment fields in pure Python — no device, browser, or JS engine required.

**Keywords**: `Douyin slider` · `BdTuring` · `rmc-captcha` · `captchaBody` · `environment patching` · `pure calculation` · `environment validation` · `signature` · `sliding captcha` · `H5 slider` · `pure Python` · `pure protocol`

### Problems this work addresses

- Challenge fetch returns an image, but verification keeps returning 5014 / VerifyErr
- Request parameters or signatures do not match and it is unclear which field is missing
- Environment fields are missing or inconsistent with the App / browser identity (device info, UA, page environment, etc.)
- Field structure and environment parameters mismatch after switching `tags_version` or SDK version
- Hard to tell signature errors, environment validation failures, rate limiting, and timeouts apart
- Want to complete the slider flow in pure Python without a browser or device

### What I did

#### App: pure protocol + environment patching

- Restored the App slider protocol flow from challenge fetch and distance recognition to verification submission, building requests and validation payloads in pure Python.
- Filled in App runtime environment fields: device info, headers, signing parameters, and context state so the protocol layer and environment layer stay consistent.
- Handled slider behavior parameters and submission fields entirely in pure Python, without a device, browser, or JS engine.
- Distinguished "signature / parameter error", "environment validation failure", "verification too frequent", and "timeout / silent refresh" response shapes.
- Validated on a ByteDance App BdTuring slider flow.

#### Web: pure protocol + environment patching

- Built the full H5 `rmc-captcha` pure protocol flow: `captcha/get` → local distance recognition → build `captchaBody` for the current version → `captcha/verify`.
- Filled in the browser environment profile (UA, page environment, version fields, `tags_version`, etc.) and kept cookies / parameters consistent.
- Aligned field structure and version differences across 1.0.0.759 / 1.0.0.965, and observed `验证通过` responses.
- Debugged 5014 / VerifyErr caused by environment mismatch or missing parameters, without running a browser.

### Known limits

- Slider updates change environment fields and signature structure and need per-version diffs.
- App environment fields are tightly coupled to device / OS version; changing the environment requires realignment.
- High-frequency requests trigger "too frequent" / rate limits; do not retry in a loop after a single failure.
- Only approach and metrics are documented here; core implementation code, keys, and ready-to-use end products are not published.

### Related topics

- [Imperva reese84 pure Python](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager pure Python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest pure protocol & recognition](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [NetEase Yidun CAPTCHA pure protocol & recognition](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [JD puzzle slider PC / M-site](https://github.com/zcx2077/jd-slider-pc-mobile)
- [Tencent CAPTCHA pure protocol & click recognition](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [Douyin Qishen pure Python](https://github.com/zcx2077/douyin-qishen-pure-python)
- [TikTok slider App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [Airline flight data crawler](https://github.com/zcx2077/airline-flight-data-crawler)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: BdTuring / rmc-captcha protocol flows, environment field alignment, signature and parameter debugging, version differences, failure code analysis
- Not shared: core implementation code, keys, environment samples, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.
