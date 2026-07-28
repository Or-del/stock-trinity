# Stock Trinity

三合一股票分析编排层：实时数据 → Serenity 产业链卡点研究 → 三棱镜三人格决策。

一句话触发完整流水线，覆盖 A股/美股/港股。

## 架构

```
Layer 1: DATA        实时行情 + K线 + 宏观数据（腾讯财经接口）
Layer 2: SERENITY    产业链卡点研究 + 供需结构判断
Layer 3: PRISM       三人格决策（Seri × 道士 × Cat）
Layer 4: VERDICT     三方结论汇总 + 操作建议
```

## 安装

```bash
# 克隆到 skills 目录
git clone https://github.com/Or-del/stock-trinity.git
cp -r stock-trinity/skills/stock-trinity ~/.qoder/skills/
```

或直接对 agent 说：

```
安装 skill：https://github.com/Or-del/stock-trinity
```

## 使用

```
trinity 分析 SNDK
帮我研究一下贵州茅台
全面看一下 NVDA
SNDK 现在能不能买
让他们吵架
```

## 致谢

- [stock-realtime-signal](https://github.com/Or-del/stock-realtime-signal) — 实时行情 + 技术评分
- [serenity-skill](https://github.com/muxuuu/serenity-skill) — 供应链卡点研究方法论
- [fate-skill](https://github.com/destiny520537work-lab/fate-skill) — 三棱镜三人格决策框架

## License

MIT
