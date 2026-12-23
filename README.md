# 深刻な不均衡データ下での企業倒産予測：機械学習モデルの比較と財務リスク信号の解釈

**Original Title**: *Corporate Bankruptcy Prediction under Severe Class Imbalance: Comparing Machine Learning Models and Explaining Financial Risk Signals*

> **💡 一言要約**: 倒産予測の罠！正攻法の検証で真の精度を暴く

| 項目 | 内容 |
|---|---|
| **著者** | S Saiyed, V Kumar, A Hasan, M Hasan |
| **掲載誌** | Finance Research Open 2026 |
| **アラートキーワード** | SMOTE |
| **原文リンク** | [https://www.sciencedirect.com/science/article/pii/S3050700626001222](https://www.sciencedirect.com/science/article/pii/S3050700626001222) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 評価指標の過大評価</b><br/>──────────────────────────────<br/>データ拡張を検証前に行い、予測精度が実際より高く出る問題があった"]
    S2["<b>【2. 本研究の着眼点】 検証手順の厳格な分離</b><br/>──────────────────────────────<br/>データ拡張を交差検証の各工程内でのみ行い、漏洩を防ぐ手法を採用"]
    S3["<b>【3. 技術的な新規性】 バイアスの定量化</b><br/>──────────────────────────────<br/>不適切な手法による精度の「膨らみ」を具体的な数値で初めて示した"]
    S4["<b>【4. 新規性による優位性】 信頼できる予測モデル</b><br/>──────────────────────────────<br/>実務で使える真の予測精度を算出し、倒産予兆を正確に説明可能にした"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

倒産企業が極めて少ない不均衡データにおける機械学習モデルの予測性能を検証した研究です。データ拡張手法（SMOTE）を交差検証の前に適用すると精度が大幅に過大評価されることを示し、正しい検証手順とリスク要因の解釈性を提示しています。

## ❓ どんな問題に取り組んだか

企業の倒産予測では、正常企業に比べ倒産例が極端に少ない「不均衡データ」が課題です。従来の研究では、データ不足を補うSMOTEなどの手法が不適切に使われることがあり、予測精度が実態よりも高く見積もられてしまう問題がありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究は、SMOTEを交差検証の「前」に行うことでROC-AUCが最大0.09、PR-AUCが最大0.67も過大評価されることを定量的に明らかにしました。適切な「フォールド内リサンプリング」の重要性を証明し、精度評価の信頼性を劇的に向上させています。さらに、モデルが何を根拠に倒産を予測したかという財務リスク信号の解釈性も提供しました。

## 🎓 大学1年生向けの解説

倒産する会社を予測するのは、砂漠で針を探すように難しい作業です。なぜなら、ほとんどの会社は倒産しないので、データが偏っているからです。この研究では、その偏りを直す「データ増強」という魔法をかけるときに、手順を間違えると「予測が当たっている」と勘違いしてしまう罠があることを発見しました。正しい分析ルールを守ることで、本当に役立つAIの予測方法を提案しています。
