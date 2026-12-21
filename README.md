# ディープラーニングとKolmogorov-Arnold Networksを用いた、動的SMOTEによるビットコインとイーサリアムの不正検知

**Original Title**: *Dynamic SMOTE-Based Oversampling for Bitcoin and Ethereum Fraud Detection Using Deep Learning and Kolmogorov-Arnold Networks*

> **💡 一言要約**: 動的データ増幅と最新AIで仮想通貨詐欺を暴く

| 項目 | 内容 |
|---|---|
| **著者** | H Khalfaoui, M Ouhssini |
| **掲載誌** | 13th International Conference on Wireless … 2026 |
| **アラートキーワード** | SMOTE |
| **原文リンク** | [https://ieeexplore.ieee.org/abstract/document/11818236/](https://ieeexplore.ieee.org/abstract/document/11818236/) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 不均衡データの壁</b><br/>──────────────────────────────<br/>不正データが少なすぎて、AIが正常な取引ばかりを学習してしまうデータ不均衡の課題"]
    S2["<b>【2. 本研究の着眼点】 動的なデータ補完</b><br/>──────────────────────────────<br/>データの分布に合わせて柔軟に合成データを生成する動的SMOTEアルゴリズムの導入"]
    S3["<b>【3. 技術的な新規性】 最新AI（KANs）の活用</b><br/>──────────────────────────────<br/>最新の数学的基盤を持つKANsを用い、複雑な取引特徴をより正確かつ効率的に抽出"]
    S4["<b>【4. 新規性による優位性】 検知能力の飛躍的向上</b><br/>──────────────────────────────<br/>BTCとETHの両ネットワークにおいて、従来手法を上回る極めて高い不正検知率を実現"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

暗号資産の取引データにおけるデータの不均衡問題を解決するため、動的SMOTE手法と最新のKolmogorov-Arnold Networks (KANs) を組み合わせた不正検知フレームワークを提案しました。データの偏りを補正しつつ、深層学習を用いることで高精度な識別を実現しています。

## ❓ どんな問題に取り組んだか

暗号資産の取引データにおいて、不正取引は正常取引に比べて極端に少なく、AIが適切に学習できない「データ不均衡」が大きな課題です。従来の単純なデータ増幅手法では、複雑な不正のパターンを十分に捉えきれず、検知漏れが発生しやすいという限界がありました。

## ✨ 何が新しい？何がすごい？（新規性）

従来のSMOTEを改良し、データ間の関係性をより柔軟に補間する『動的SMOTE』を導入した点が大きな特徴です。さらに、最新の数学的基盤を持つニューラルネットワーク構造であるKolmogorov-Arnold Networks (KANs) を不正検知に初めて統合しました。これにより、ビットコインとイーサリアムの両ネットワークにおいて、複雑な非線形関係を効率的に学習し、従来モデルを凌駕する検知性能を達成しています。

## 🎓 大学1年生向けの解説

仮想通貨の取引の中から悪い人の行動を見つけるのは、巨大な砂場の中から数粒の特定の砂を探すように大変な作業です。悪い取引は数がとても少ないため、普通のAIでは見逃してしまいます。この研究では、その少ないデータを賢く増やす技術と、最新の数学を応用した強力なAIを組み合わせることで、隠れた詐欺取引を非常に高い精度で見抜けるようにしました。
