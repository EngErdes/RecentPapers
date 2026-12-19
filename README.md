# 衝突試験におけるエネルギー散逸解析のための写真測量を用いた3次元破片追跡と形状復元

**Original Title**: *Photogrammetric 3D Fragment Tracking and Shape Reconstruction for Energy Dissipation Analysis in Impact Tests*

> **💡 一言要約**: 単一カメラで衝突破片を3D追跡しエネルギーを解析

| 項目 | 内容 |
|---|---|
| **著者** | M Davoudkhani, HG Maas |
| **掲載誌** | The International Archives of the Photogrammetry … 2026 |
| **アラートキーワード** | Multi Camera Tracking |
| **PDF** | [https://isprs-archives.copernicus.org/articles/L-2-W1-2026/89/2026/isprs-archives-L-2-W1-2026-89-2026.pdf](https://isprs-archives.copernicus.org/articles/L-2-W1-2026/89/2026/isprs-archives-L-2-W1-2026-89-2026.pdf) |
| **原文リンク** | [https://isprs-archives.copernicus.org/articles/L-2-W1-2026/89/2026/isprs-archives-L-2-W1-2026-89-2026.pdf](https://isprs-archives.copernicus.org/articles/L-2-W1-2026/89/2026/isprs-archives-L-2-W1-2026-89-2026.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 複数カメラ必須の壁</b><br/>──────────────────────────────<br/>計測には複数台のカメラが必要で、設置環境やコストが大きな制約となっていた"]
    S2["<b>【2. 本研究の着眼点】 単一視点の有効活用</b><br/>──────────────────────────────<br/>1台のカメラ映像のみから3次元的な位置と形状を推定するアプローチを採用"]
    S3["<b>【3. 技術的な新規性】 写真測量による復元</b><br/>──────────────────────────────<br/>破片の動きと形状変化を統合して処理する独自の3Dトラッキングアルゴリズム"]
    S4["<b>【4. 新規性による優位性】 精密な散逸解析の実現</b><br/>──────────────────────────────<br/>簡素な設備で衝突時の複雑なエネルギー散逸を高精度に定量化できるようになった"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

衝突試験で発生する破片のエネルギー散逸を精密に分析するため、写真測量技術を応用した新しい3次元追跡および形状復元手法を提案しています。特に、設置条件の制約により複数台のカメラが使えない「単一カメラ」の環境下でも、ロバストに破片の挙動を捉えるアプローチを実現しました。

## ❓ どんな問題に取り組んだか

従来の衝突試験における3次元計測は、複数カメラを用いたステレオ構成が主流でしたが、実験スペースやコストの制約により単一カメラしか設置できない状況が多々ありました。また、高速で不規則に飛散する破片の形状と運動エネルギーの変化を正確に同時に把握することは技術的に非常に困難でした。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の核心は、単一カメラの映像からでも写真測量の原理を用いて、破片の3次元軌跡と動的な形状変化を同時に復元・追跡する点にあります。先行研究では多視点情報を前提とするものが多かったのに対し、本手法は制限された視界条件でも高い精度で破片の物理量を算出できるアルゴリズムを導入しました。これにより、衝突時のエネルギー散逸をより詳細に定量化することが可能となりました。

## 🎓 大学1年生向けの解説

物をぶつけて壊す実験（衝突試験）では、バラバラになった破片がどのように飛び散り、どれだけのエネルギーを持っていたかを調べることが重要です。これまでは多くのカメラを使って立体的に撮影する必要がありましたが、この研究はカメラ1台だけでも、写真から立体を復元する特殊な計算を使って、破片の動きと形を3次元で再現することに成功しました。これにより、より簡便な装置で高度な事故分析や材料の強さの調査ができるようになります。
