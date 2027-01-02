# 最適性よりまず実行可能性を：エンドツーエンドLLM組合せ最適化のための実行可能性整合方策最適化

**Original Title**: *Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization*

> **💡 一言要約**: 制約遵守を最優先しLLMの最適化能力を覚醒させる

| 項目 | 内容 |
|---|---|
| **著者** | Z Yu, J Chen, J Wang, J Zhou |
| **掲載誌** | arXiv preprint arXiv:2612.43545 2026 |
| **アラートキーワード** | optimization |
| **PDF** | [https://arxiv.org/pdf/2612.43545](https://arxiv.org/pdf/2612.43545) |
| **Git リポジトリ** | [https://github.com/yuzikang0/FAPO](https://github.com/yuzikang0/FAPO) |
| **原文リンク** | [https://arxiv.org/pdf/2612.43545](https://arxiv.org/pdf/2612.43545) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 従来手法の停滞</b><br/>──────────────────────────────<br/>制約遵守と質の向上を同時に狙うため、どちらも達成できず学習が失敗する。"]
    S2["<b>【2. 本研究の着眼点】 段階的な学習戦略</b><br/>──────────────────────────────<br/>「良い解」を探す前に、まずは「ルールを守った解」を出せる能力を重視した。"]
    S3["<b>【3. 技術的な新規性】 FAPOアルゴリズム</b><br/>──────────────────────────────<br/>実行可能性を優先的に評価する報酬系を組み込み、LLMの行動を強力に制御。"]
    S4["<b>【4. 新規性による優位性】 圧倒的な正解率</b><br/>──────────────────────────────<br/>複雑な制約下でも確実にルールを守りつつ、高品質な解を生成可能になった。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

大規模言語モデル（LLM）を用いて組合せ最適化問題を解く際、解の質（最適性）よりも制約の遵守（実行可能性）を優先して学習させる新手法「FAPO」を提案しました。強化学習の一種であるGRPOを拡張し、モデルがまずルールを守った有効な解を出力できるように導くことで、複雑な問題の解決能力を大幅に向上させています。

## ❓ どんな問題に取り組んだか

組合せ最適化問題をLLMで解く際、提示された解がルールを無視している（実行不可能）ケースが多く、学習が停滞する課題がありました。従来の強化学習では「ルールの遵守」と「解の良さ」を同時に最適化しようとするため、モデルが混乱し、結果としてどちらも中途半端になる傾向がありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究は、実行可能性を最適性よりも優先して学習させる「Feasibility-Aligned Policy Optimization (FAPO)」を開発した点が画期的です。具体的には、GRPOの枠組みにおいて制約充足に特化した報酬設計を導入し、モデルがまず「正しい形式の解」を出せるように整列させます。これにより、巡回セールスマン問題（TSP）などの難問において、従来の手法を凌駕する実行可能率と解の品質を達成しました。

## 🎓 大学1年生向けの解説

組合せ最適化とは、「効率的な配達ルートを見つける」ようなパズルを解くことです。これまでのAIは、近道を探そうとするあまり、肝心の「全ての届け先に寄る」というルールを忘れてしまうことがよくありました。この研究では、AIに「まずは何よりルールを100%守ること」を徹底的に教え込む新しい教育法を作りました。ルールを完璧に守れるようになってから「より良い答え」を探させることで、非常に難しいパズルでも正確に解けるようになったのです。
