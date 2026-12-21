# 階層型XGBoostと各層SMOTEを用いたIoT侵入検知とSHAPによる説明性

**Original Title**: *Three-Tier Hierarchical XGBoost for IoT Intrusion Detection with Per-Level SMOTE and SHAP Explainability*

> **💡 一言要約**: 階層化と不均衡解消でIoTの脅威を緻密に見抜く

| 項目 | 内容 |
|---|---|
| **著者** | C Sathwik, GS Ram, KP Kumar, B Thiyam |
| **掲載誌** | 4th International Conference on … 2026 |
| **アラートキーワード** | SMOTE |
| **原文リンク** | [https://ieeexplore.ieee.org/abstract/document/11823007/](https://ieeexplore.ieee.org/abstract/document/11823007/) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 不均衡データへの脆弱性</b><br/>──────────────────────────────<br/>極端に少ない種類の攻撃を既存モデルでは正確に検知できず見逃していた。"]
    S2["<b>【2. 本研究の着眼点】 3段階の階層的分類</b><br/>──────────────────────────────<br/>全体を一度に判定せず、正常/異常から順に深掘りする階層構造で精度を高めた。"]
    S3["<b>【3. 技術的な新規性】 厳密な各層SMOTE適用</b><br/>──────────────────────────────<br/>評価の公平性を保ちつつ、各階層の訓練データのみを拡張し不均衡を解消した。"]
    S4["<b>【4. 新規性による優位性】 高い精度と説明性の両立</b><br/>──────────────────────────────<br/>113:1の不均衡を克服し、SHAPにより判定の根拠まで示せるようになった。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

IoTネットワークにおける深刻なクラス不均衡を解消するため、3段階の階層構造を持つXGBoostモデルを提案しています。各階層で独立してSMOTEによるデータ拡張を適用し、SHAPを用いて判定の根拠を可視化することで、高精度かつ信頼性の高い検知を実現しました。

## ❓ どんな問題に取り組んだか

IoT環境では正常通信と攻撃通信の比率が最大113:1という極端な不均衡にあり、従来の機械学習モデルでは頻度の低い攻撃を正確に識別できませんでした。また、複雑なモデルの判断根拠がブラックボックス化している点も実運用上の課題でした。

## ✨ 何が新しい？何がすごい？（新規性）

1つのモデルで全てを分類するのではなく、3段階の階層型XGBoostにより段階的に攻撃を特定するアプローチを採用しました。データリークを防ぐため、訓練用フォルダ内でのみ各階層独立してSMOTE(k=5)を適用し、極端な不均衡データを適切に扱えるようにしています。さらにSHAPを統合することで、各階層の予測に対する特徴量の影響度を明確にし、検知結果に法医学的な説明性を付与した点が主要な貢献です。

## 🎓 大学1年生向けの解説

スマート家電などのIoT機器をサイバー攻撃から守るための、より賢い「AIの番人」を作る研究です。このAIは、まず『怪しい通信か』、次に『大まかな攻撃の種類』、最後に『具体的な攻撃手法』というように、3ステップで段階的にチェックを行います。データが少なくて学習しにくい攻撃も、最新のデータ補完技術で克服し、さらに『なぜ危険だと判断したのか』を人間にもわかる形で教えてくれます。これにより、複雑な攻撃をより確実に見つけ出し、対策しやすくしています。
