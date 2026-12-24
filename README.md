# 抖音滑块 App / Web 双端（BdTuring / rmc-captcha）

> 抖音滑块的两条路线：App 端走真机自动化（adb + OpenCV + 内核 evdev 多点触控注入），Web 端走 H5 `rmc-captcha` 纯协议（取题 → 距离识别 → 生成 `captchaBody` → verify）。

**关键词 / Keywords**：`抖音滑块` · `Douyin slider` · `BdTuring` · `rmc-captcha` · `captchaBody` · `滑动验证码` · `Android` · `adb` · `OpenCV` · `evdev` · `多点触控` · `H5 滑块` · `pure protocol`

## 如果你正在遇到这些问题

- App 滑块一直提示 `[5014] 操作过快` / `[5009] 验证频繁` / 验证超时
- 截图看得到滑块，但代码找不到拼图块或缺口
- `adb shell input` 注入不生效，或被检测为机器操作
- 拖拽轨迹看起来对，但松手后只换图、不通过
- Web 端 `rmc-captcha` 的 `captchaBody` 被拒，返回 5014 / VerifyErr
- 换了 `tags_version` 或 SDK 版本后环境参数对不上

## 做了什么

### App 端：真机自动化过滑块

- adb 截图，自动定位滑块弹窗、拼图块和候选缺口；用「边缘形状 + 块内纹理 NCC」双判据投票选缺口，不依赖人工给缺口小图。
- 生成拟人化轨迹：加速 → 匀速 → 减速 + 末端微调 + 低频 Y 轴漂移，避免瞬发被判定为机器操作。
- 用内核 `evdev` 直接注入完整多点触控事件（包括接触面积 `TOUCH_MAJOR`、Y 抖动、down / move / up 同批次），不依赖 `input tap`。
- 总结并区分了四种失败形态：操作过快（5014）、验证频繁（5009）、验证超时、纯换图（轨迹 / 触摸被判假）。
- 在字节系 App 的 BdTuring 登录滑块上端到端验证通过，弹窗消失回到业务页。

### Web 端：H5 `rmc-captcha` 纯协议

- 走通 `captcha/get` 取题 → 本地距离识别 → 按当前版本生成 `captchaBody` → `captcha/verify` 的纯协议链路。
- 对齐过 1.0.0.759 / 1.0.0.965 的 `tags_version`、环境画像、`captchaBody` 字段结构和提交参数。
- 用真实 `/captcha/get` + `/captcha/verify` 联调，观察到 `{"code":200,"message":"验证通过"}` 返回。
- 处理过 UA / cookie / 现场参数不一致导致的 5014 / VerifyErr 排查。

## 已知边界

- App 滑块与设备、系统版本、屏幕分辨率有关，换设备需要重新校准几何参数；连续刷新会触发频控，单次失败后不要连刷。
- Web 端 `rmc-captcha` 版本迭代会改字段和环境参数，需要按版本做差分；风控偶发放行不能作为长期判据。
- 这里只记录思路与指标，不公开核心实现代码、密钥和可直接复用的成品。

## 相关专题

- [Imperva reese84 纯算](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager 纯算](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest 纯协议与识别](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [抖音七神纯算](https://github.com/zcx2077/douyin-qishen-pure-python)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub）
- 可以聊：BdTuring 滑块判据、多点触控注入、轨迹与失败码、rmc-captcha 版本差异、captchaBody 结构
- 不公开：核心实现代码、密钥、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Two routes for Douyin slider CAPTCHA: App side uses real-device automation (adb + OpenCV + kernel evdev multi-touch injection); Web side uses a pure protocol flow for H5 `rmc-captcha` (fetch challenge → distance recognition → build `captchaBody` → verify).

**Keywords**: `Douyin slider` · `BdTuring` · `rmc-captcha` · `captchaBody` · `slider captcha` · `Android` · `adb` · `OpenCV` · `evdev` · `multi-touch` · `H5 slider` · `pure protocol`

### Problems this work addresses

- App slider keeps showing `[5014] too fast` / `[5009] too frequent` / verification timeout
- The slider is visible in screenshots, but code cannot locate the puzzle piece or gap
- `adb shell input` injection does not work or is detected as automation
- The trajectory looks right, but releasing only refreshes the image without passing
- Web `rmc-captcha` rejects `captchaBody` with 5014 / VerifyErr
- Environment parameters mismatch after changing `tags_version` or SDK version

### What I did

#### App: real-device automation

- Screenshot via adb, automatically locate the slider popup, puzzle piece, and candidate gaps; vote with two criteria — edge shape and inner-texture NCC — without requiring a separate gap crop.
- Generate human-like trajectories: accelerate → constant speed → decelerate + end adjustments + low-frequency Y drift, avoiding instantaneous drags detected as automation.
- Inject full multi-touch events directly through kernel `evdev` (including touch area `TOUCH_MAJOR`, Y jitter, and down / move / up in one batch), instead of `input tap`.
- Classified four failure modes: too fast (5014), too frequent (5009), timeout, and silent image refresh (trajectory / touch judged fake).
- End-to-end passed on a ByteDance App BdTuring login slider; the popup disappeared and returned to the business page.

#### Web: H5 `rmc-captcha` pure protocol

- Built the full flow: `captcha/get` → local distance recognition → build `captchaBody` for the current version → `captcha/verify`.
- Aligned `tags_version`, environment profile, `captchaBody` field structure, and submission parameters across 1.0.0.759 / 1.0.0.965.
- Tested against real `/captcha/get` + `/captcha/verify` endpoints and observed `{"code":200,"message":"验证通过"}` responses.
- Debugged 5014 / VerifyErr caused by mismatched UA, cookies, or live session parameters.

### Known limits

- App slider depends on device, OS version, and screen resolution; geometry must be recalibrated on a new device. Repeated refreshes trigger rate limits — do not retry in a loop after a single failure.
- Web `rmc-captcha` version updates change fields and environment parameters and need per-version diffs; occasional risk-control passes are not a reliable long-term signal.
- Only approach and metrics are documented here; core implementation code, keys, and ready-to-use end products are not published.

### Related topics

- [Imperva reese84 pure Python](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager pure Python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest pure protocol & recognition](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [Douyin Qishen pure Python](https://github.com/zcx2077/douyin-qishen-pure-python)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Happy to discuss: BdTuring slider criteria, multi-touch injection, trajectory and failure codes, rmc-captcha version differences, captchaBody structure
- Not shared: core implementation code, keys, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.