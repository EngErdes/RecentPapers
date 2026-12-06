# 複雑なプロセスに対する動的潜在変数法を用いた異常検知と故障診断

**Original Title**: *Anomaly detection and fault diagnosis based on dynamic latent variable methods for complex processes*

> **💡 一言要約**: 見えない変動を捉え、複雑な故障を早期に発見する

| 項目 | 内容 |
|---|---|
| **著者** | S CHEN |
| **掲載誌** | 2026 |
| **アラートキーワード** | kalman filter  "anomaly ... |
| **PDF** | [https://commons.ln.edu.hk/cgi/viewcontent.cgi?article=1314&context=otd](https://commons.ln.edu.hk/cgi/viewcontent.cgi?article=1314&context=otd) |
| **原文リンク** | [https://commons.ln.edu.hk/cgi/viewcontent.cgi?article=1314&context=otd](https://commons.ln.edu.hk/cgi/viewcontent.cgi?article=1314&context=otd) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 従来手法のボトルネック</b><br/>──────────────────────────────<br/>静的な解析手法では時間の経過による変動や複雑な内部挙動を捉えきれない課題があった。"]
    S2["<b>【2. 本研究の着眼点】 動的潜在変数の活用</b><br/>──────────────────────────────<br/>観測できない内部の状態をモデル化し、時間の変化に伴う影響を直接評価するアプローチを採用。"]
    S3["<b>【3. 技術的な新規性】 カルマンフィルタの融合</b><br/>──────────────────────────────<br/>DLVモデルにカルマンフィルタを組み込み、ノイズに強く最適な推定を行う構造を構築。"]
    S4["<b>【4. 新規性による優位性】 複雑な異常の早期発見</b><br/>──────────────────────────────<br/>動的な変化やノイズに埋もれた微細な故障も、高い精度で即座に検知・診断することが可能。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

複雑な産業プロセスにおいて、観測不可能な内部状態の変動を考慮した動的潜在変数（DLV）法による異常検知と故障診断のフレームワークを提案しています。カルマンフィルタを用いた線形状態空間モデルにより、ガウスノイズが含まれる環境下でも最適な推定と高精度な監視を実現しています。

## ❓ どんな問題に取り組んだか

現代の複雑な産業システムでは、直接測定できない内部変数（潜在変数）が動的に変化するため、従来の静的な手法では正確な状態把握が困難でした。特にノイズが多い環境での微細な異常や、プロセスの経時変化に伴う故障の早期発見が大きな課題となっていました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究は、動的潜在変数（DLV）モデルにカルマンフィルタを統合し、ガウスノイズ下でも最適な線形再帰推定を可能にする新しい監視フレームワークを構築しました。従来のDLV法よりも時間的な相関関係を厳密に処理でき、動的なプロセス挙動を正確にモデル化できる点が画期的です。これにより、定常状態だけでなく非定常な運転条件下での診断精度を大幅に向上させました。

## 🎓 大学1年生向けの解説

工場の機械やプラントなどの複雑な装置は、常に少しずつ状態が変化しており、表面的なデータだけでは故障の予兆がわかりにくいことがあります。この研究は、「直接は見えないけれど重要な変化」を数学的なモデル（潜在変数）として予測し、ノイズに強いフィルター（カルマンフィルタ）を使って正確に捉える技術を開発しました。これにより、機械が本格的に壊れる前に「いつもと違う」というサインを精度良く見つけることができるようになります。
