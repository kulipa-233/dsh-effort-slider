## 0.2.20  初版：composer 右侧「思考强度」芯片 + GPT 风格滑杆，最右档启停火力全开。

- Ultra 回归所有路由：任何声明了 `max` 的模型（含 GPT `low/medium/high/xhigh/max`）都在最后追加 Ultra；
  原生档位仍按 `order` 升序，适配器若自带 ultra 也不会重复。
- Ultra 注入按 provider 选文案：DeepSeek 沿用「预算无上限」，OpenAI/Claude 等改用中立文案
  （`fallbackNotice` / `noticeByProvider` 可配）；`throttleProviders` 默认空数组 = 所有路由可注入。
- Max 档恢复专属观感：琥珀色填充/标题/触发器文字，且不点 Fast 时粒子也以 68 px/s 漂移；
  Max+Fast 95 px/s，Ultra 68、Ultra+Fast 118（带 1.2s 加速段）。
- reset 同时清掉合成 Ultra 的 armed 状态；模型链接提示改为 provider 中立的「Ultra = max 档 + 提示词」。
- 测试 40 项：新增 GPT 档位顺序、非 DeepSeek 路由 Ultra、Max 颜色/粒子、按 provider 选文案的覆盖。
