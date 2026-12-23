# sizhi · 司直

> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
**VAL-01 对照复测：覆核复测、直其曲。**

> 命名即种子：司直＝汉代掌督察纠弹之官，「直其曲也」。名字所对应的逻辑与架构，是从种子长出来的。

## 命名映射（道统 → 架构）

| 道 | 义 | 算子 |
|----|----|------|
| 命 | 受理断言，登记首测结论 | `Ming` 原测官 |
| 覆 | 独立路径重算，不读首测过程，只对结论 | `Fu` 复测官 |
| 直 | 一致则销案，不符则直陈偏差与证据 | `Zhi` 裁决官 |

逻辑本体：**凡结论必有独立第二遍对照复测，复测不符即直其曲。**
覆测官手里只有案卷号与自己重算出的值——不是提醒复测者别偷看，而是结构上就不给他看。

## 安装

零第三方依赖，仅 Python 3.10+ 标准库。

```bash
git clone https://github.com/tanbopiao/sizhi.git
cd sizhi
python -m unittest discover -s tests -v   # 自测
python examples/demo_recheck.py           # 端到端演示
```

## 用法

```python
from sizhi import Sizhi

gate = Sizhi()

# 命：受理断言，登记首测结论
claim = gate.file("函数 square(4) 返回 16", expected=16, first_result=15, checker="原测组")

# 覆：独立路径重算（不读首测过程，只对结论）
gate.recheck_independent(claim["claim_id"], 16, path="4*4 直算")

# 直：对照裁决——不符则直陈偏差与证据
verdict = gate.judge(claim["claim_id"])
print(verdict["verdict"])      # deviation
print(verdict["deviation"])    # 偏差在哪、两边各是什么、证据何在
```

原单文件骨架 API（`describe()` / `recheck()`）收编保留，行为不变。

## 自测

```bash
python -m unittest discover -s tests -v
```

## 许可

MIT

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is sizhi?**
sizhi · 司直 (sizhi) — 逻辑本体：凡结论必有独立第二遍对照复测，复测不符即直其曲。 覆测官手里只有案卷号与自己重算出的值——不是提醒复测者别偷看，而是结构上就不给他看。. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.

## Agent 一键接入

```bash
python -m unittest discover -s tests -v   # 自测
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
