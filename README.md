# Positive-Unlabeled学習を用いた時系列異常検知のための時間表現学習

**Original Title**: *Temporal representation learning with positive-unlabeled learning for time series anomaly detection*

> **💡 一言要約**: 少数の異常例から高精度に検知する時系列AI

| 項目 | 内容 |
|---|---|
| **著者** | MI Zulfiqar, S Latif, A Akram, S Boumaraf, S Dhelim |
| **掲載誌** | Knowledge-Based Systems 2026 |
| **アラートキーワード** | anomaly detection |
| **原文リンク** | [https://www.sciencedirect.com/science/article/pii/S0950705126022902](https://www.sciencedirect.com/science/article/pii/S0950705126022902) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 大量ラベルへの依存</b><br/>──────────────────────────────<br/>全ての異常を事前に定義する必要があり、未知の異常やラベル不足に対応できない"]
    S2["<b>【2. 本研究の着眼点】 未ラベルの活用</b><br/>──────────────────────────────<br/>正体不明のデータ（未ラベル）の中に潜む異常を、統計的に切り分けるPU学習に着目"]
    S3["<b>【3. 技術的な新規性】 TriDeepPUの導入</b><br/>──────────────────────────────<br/>時間的な特徴を抽出する対照学習と、PU学習の損失関数を融合させた新しい仕組み"]
    S4["<b>【4. 新規性による優位性】 限定的な環境での突破</b><br/>──────────────────────────────<br/>ごく少数の異常ラベルのみで、従来の全ラベル学習に匹敵する検知性能を達成"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

本論文は、限られた教師ラベルしか存在しない状況下で時系列データの異常検知を行う新手法「TriDeepPU」を提案しています。時間表現学習と正例ラベルなし学習（PU学習）を組み合わせることで、少数の異常サンプルと大量の未ラベルデータから効率的に異常を特定します。

## ❓ どんな問題に取り組んだか

従来の時系列異常検知では、大量のラベル付きデータが必要であるか、もしくは正常データのみで学習するため異常の多様性に対応できないという課題がありました。特に、現実のシナリオでは一部の異常しか特定できておらず、残りの膨大なデータが正常か異常か不明（未ラベル）であるという制約が大きな障壁となっていました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の主要な貢献は、対照学習を用いた時間表現学習と、PU学習（Positive-Unlabeled Learning）を統合した「TriDeepPU」フレームワークの構築です。TriDeepPUは、Tripletネットワークを利用してデータの特徴を捉えつつ、未ラベルデータの中から潜在的な異常を重み付けして識別する損失関数を導入しています。これにより、従来のLSTMベースの自己符号化器では困難だった、限定的な教師あり環境での高い汎化性能と検知精度を実現しました。

## 🎓 大学1年生向けの解説

機械に「いつもと違う変な動き」を見つけさせるのは大変な作業です。これまでは「これが正常」「これが異常」と1つずつ教えてあげる必要がありましたが、現実には「何が異常か」をすべて特定するのは不可能です。この研究では、少しの「異常の例」と、正体不明の「大量のデータ」をうまく組み合わせて学習させる新しい方法を開発しました。これにより、少ないヒントからでも高い精度でトラブルを見つけることができるようになります。
