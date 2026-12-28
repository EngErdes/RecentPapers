# ソフトウェアの欠陥予測と分類を自動化するAI駆動型フレームワーク

**Original Title**: *An AI-Driven Framework for Automated Software Defect Prediction and Classification*

> **💡 一言要約**: AIでソフトのバグを予測し、理由まで解説。

| 項目 | 内容 |
|---|---|
| **著者** | YK Polishetty |
| **掲載誌** | IEEE 32nd International Conference on Parallel … 2026 |
| **アラートキーワード** | SMOTE |
| **原文リンク** | [https://www.computer.org/csdl/proceedings-article/icpads/2026/454600a474/2mvpYcVMfzW](https://www.computer.org/csdl/proceedings-article/icpads/2026/454600a474/2mvpYcVMfzW) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 データの偏りと不透明性</b><br/>──────────────────────────────<br/>バグが少ない不均衡なデータでは精度が出ず、予測の根拠も不明という限界があった。"]
    S2["<b>【2. 本研究の着眼点】 統合的な予測基盤の構築</b><br/>──────────────────────────────<br/>不均衡対策、アンサンブル学習、説明可能性の3つを一つの枠組みで統合する着想。"]
    S3["<b>【3. 技術的な新規性】 ハイブリッド投票とSHAP</b><br/>──────────────────────────────<br/>最適化された合議制モデルと、判断の重要度を可視化するSHAPを組み合わせた仕組み。"]
    S4["<b>【4. 新規性による優位性】 高精度で納得感ある予測</b><br/>──────────────────────────────<br/>不均衡データでも高い識別性能を発揮し、開発者の迅速なバグ修正を強力に支援。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

本研究は、ソフトウェアのバグを自動的に予測・分類するための統合AIフレームワークを提案しています。最適化されたハイブリッド投票アルゴリズム、データ不均衡を解消するSMOTE、そして予測根拠を可視化するSHAPを組み合わせることで、高精度かつ透明性の高い検知を実現しました。

## ❓ どんな問題に取り組んだか

ソフトウェア開発におけるバグ検出は手動に頼る部分が多く、非効率という課題がありました。また、既存のAIモデルでは「正常データが圧倒的に多い」というデータの偏りにより精度が低下しやすく、予測の根拠がブラックボックス化している点も実用上の障壁でした。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の核心は、複数のモデルを組み合わせる「ハイブリッド投票」を最適化し、SMOTEによるデータ不均衡対策と統合した点にあります。さらに、SHAP（Shapley Additive Explanations）を導入することで、AIがどのコードの特徴を見てバグと判断したかを明示することを可能にしました。これにより、予測精度を高めるだけでなく、開発者がAIの判断を納得して修正作業を行える包括的な仕組みを提供しています。

## 🎓 大学1年生向けの解説

プログラミングをしていると必ずバグが出ますが、それをAIが自動で見つけてくれる技術についての研究です。ただ「バグがある」と言うだけでなく、AIがなぜそう判断したのかを人間に分かりやすく説明してくれるのが特徴です。また、データの偏りを調整する工夫をしているので、滅多に起きないバグも見逃しにくい賢いAIになっています。これを使えば、エンジニアはどこを直すべきか迷わずに済みます。
