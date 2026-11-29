# 電気自動車の内部故障に対する異常検知システム

**Original Title**: *Anomaly Detection System for Internal Faults in Electric Vehicles*

> **💡 一言要約**: EKFと機械学習でEVの内部故障を早期検知

| 項目 | 内容 |
|---|---|
| **著者** | SP Nabab, SZM Intekhab, SSA Kadir, SN Mansoor |
| **掲載誌** | International Journal of Scientific … 2026 |
| **アラートキーワード** | kalman filter  "anomaly ... |
| **PDF** | [https://ijsrem.com/download/anomaly-detection-system-for-internal-faults-in-electric-vehicles/fulltext.pdf](https://ijsrem.com/download/anomaly-detection-system-for-internal-faults-in-electric-vehicles/fulltext.pdf) |
| **原文リンク** | [https://ijsrem.com/download/anomaly-detection-system-for-internal-faults-in-electric-vehicles/fulltext.pdf](https://ijsrem.com/download/anomaly-detection-system-for-internal-faults-in-electric-vehicles/fulltext.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 精度不足と計算コストの課題</b><br/>──────────────────────────────<br/>従来の診断法はノイズに弱く、走行中の複雑な電圧変化から故障を見分けるのが困難だった。"]
    S2["<b>【2. 本研究の着眼点】 推定値と実測値の乖離に着目</b><br/>──────────────────────────────<br/>EKFで計算した「理想的な状態」と実際のデータを比較し、異常成分を抽出する着想を得た。"]
    S3["<b>【3. 技術的な新規性】 EKFとAIのハイブリッド化</b><br/>──────────────────────────────<br/>状態推定器と外れ値検知AIを統合し、低負荷かつ高精度なオンボード診断アルゴリズムを構築。"]
    S4["<b>【4. 新規性による優位性】 高精度なリアルタイム検知</b><br/>──────────────────────────────<br/>計算負荷を抑えつつ、従来の監視手法を上回る精度で内部故障の早期発見が可能になった。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

拡張カルマンフィルタ（EKF）と機械学習アルゴリズムである「アイソレーションフォレスト」を組み合わせた、電気自動車の短絡故障診断技術を提案しています。リアルタイムの電圧観測データに基づき、車両に搭載可能なシステムで高精度な異常検知を実現しています。

## ❓ どんな問題に取り組んだか

電気自動車のバッテリーや回路における短絡故障は重大な事故を招く可能性がありますが、走行中の複雑な環境下で微細な異常をリアルタイムに検知することは困難でした。また、従来の診断手法ではノイズの影響を受けやすく、検知の精度と速度の両立が課題となっていました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の核心は、動的な状態推定に優れた拡張カルマンフィルタ（EKF）と、異常値検出に特化したアイソレーションフォレストを統合した点にあります。EKFを用いて理想的な電圧状態を推定し、実測値との誤差を機械学習で分析することで、従来のしきい値判定では見逃されていた微小な異常を分離することに成功しました。これにより、車載デバイス上で実行可能な軽量かつ高精度な診断システムを実現しています。

## 🎓 大学1年生向けの解説

電気自動車は巨大な電池を積んで走っていますが、その内部でショート（短絡）が起きると火災などの大事故に繋がります。この研究では、「これから電圧がどう動くはずか」を予測する数学モデルと、「普段とは違う動き」を瞬時に見抜くAIを組み合わせた新しい見守りシステムを作りました。これにより、人間には気づけないような小さな故障の兆候を、車が走りながら自分で発見できるようになります。いわば、車専属の「AIドクター」を助手席に乗せているような仕組みです。
