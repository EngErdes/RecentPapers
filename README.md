# 連続時間不確かさシステムに対するミニマックス法に基づくH∞ロバスト・カルマンフィルタ

**Original Title**: *A Minimax-Based H∞-Robustified Kalman Filtering for Continuous-Time Uncertain Systems*

> **💡 一言要約**: 不確かさに強い、最強のカルマンフィルタ。

| 項目 | 内容 |
|---|---|
| **著者** | B Rudianto, MS Muhafzan, S Sy |
| **掲載誌** | Minimax Theory and its Applications 2026 |
| **アラートキーワード** | kalman filter |
| **PDF** | [https://journalmta.com/index.php/jmta/article/download/977/688](https://journalmta.com/index.php/jmta/article/download/977/688) |
| **原文リンク** | [https://journalmta.com/index.php/jmta/article/download/977/688](https://journalmta.com/index.php/jmta/article/download/977/688) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 モデル誤差への脆弱性</b><br/>──────────────────────────────<br/>システムの不確かさや外乱により、推定精度が著しく低下する。"]
    S2["<b>【2. 本研究の着眼点】 ミニマックス戦略の導入</b><br/>──────────────────────────────<br/>最悪の外乱条件下での誤差を最小化する、ロバストな設計思想を採用。"]
    S3["<b>【3. 技術的な新規性】 H∞とカルマンの融合</b><br/>──────────────────────────────<br/>H∞制御の安定性とカルマンフィルタの推定精度を統合した新アルゴリズム。"]
    S4["<b>【4. 新規性による優位性】 精度と耐性の両立</b><br/>──────────────────────────────<br/>低いRMSEと優れた外乱抑制を同時に達成し、信頼性を大幅に向上。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

構造化された動的な不確かさを持つ連続時間線形システムに対し、H∞制御とカルマンフィルタを融合させたハイブリッド設計を提案しています。この手法は、従来のフィルタよりも低い二乗平均平方根誤差（RMSE）を実現し、外乱に対する耐性を大幅に向上させています。

## ❓ どんな問題に取り組んだか

従来のカルマンフィルタはシステムモデルが正確であることを前提としており、現実のシステムに含まれる不確かさや外乱に対して推定精度が低下する課題がありました。特に、動的な構造を持つ不確かさが存在する連続時間システムにおいて、安定性と精度の両立が困難でした。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の新規性は、ミニマックス理論を用いてH∞ロバスト性能をカルマンフィルタに組み込んだハイブリッド設計にあります。先行研究とは異なり、構造化された不確かさを数学的に厳密に考慮した上で、最悪の条件下での誤差を最小化する最適化を行っています。これにより、外乱を効果的に減衰させつつ、推定精度の指標であるRMSEを従来手法よりも低減させることに成功しました。

## 🎓 大学1年生向けの解説

センサーで得たデータから、物の動きや状態を予測する技術を「フィルタ」と呼びます。しかし、現実は計算通りにいかない「ノイズ」や「想定外のズレ」がたくさんあります。この研究は、そのズレを「最悪の事態」まであらかじめ想定して計算に組み込むことで、どんなに状況が悪くても正確に予測し続けられる、とても頑丈な計算方法を開発しました。
