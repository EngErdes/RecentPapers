# YOLOv8とDeepSORTを用いた解像度に依存しないリアルタイム車両計測

**Original Title**: *Resolution-Independent Real-Time Vehicle Counting Using YOLOv8 and DeepSORT*

> **💡 一言要約**: 画質を問わず正確に車を数えるAI技術

| 項目 | 内容 |
|---|---|
| **著者** | AT Mahmoud, M Shammaa |
| **掲載誌** | IEEE 8th Novel Intelligent and Leading Emerging … 2026 |
| **アラートキーワード** | Multi Camera Tracking |
| **原文リンク** | [https://ieeexplore.ieee.org/abstract/document/11817623/](https://ieeexplore.ieee.org/abstract/document/11817623/) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 画質低下と二重計測</b><br/>──────────────────────────────<br/>解像度変化に弱く、同じ車両を何度も数えてしまう精度の低さが課題だった。"]
    S2["<b>【2. 本研究の着眼点】 環境に依存しない柔軟性</b><br/>──────────────────────────────<br/>どんな解像度のカメラでも、安定して車両を特定・追跡できる仕組みを模索。"]
    S3["<b>【3. 技術的な新規性】 最新モデルの最適統合</b><br/>──────────────────────────────<br/>YOLOv8とDeepSORTを組み合わせ、重複を防ぐ独自の判定ロジックを実装。"]
    S4["<b>【4. 新規性による優位性】 実用的なリアルタイム性</b><br/>──────────────────────────────<br/>高精度と処理速度を両立し、現場を選ばない柔軟な導入が可能になった。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

固定カメラの映像から車両をリアルタイムで計測するため、YOLOv8による検出とDeepSORTによる追跡を組み合わせたシステムを提案しています。映像の解像度に左右されない柔軟な設計により、重複カウントを抑えながら高精度な交通量調査を可能にしました。

## ❓ どんな問題に取り組んだか

従来の車両計測システムは、カメラの解像度が変わると精度が低下したり、同じ車両を二度数えてしまう「二重カウント」が発生したりする課題がありました。また、高い精度を維持しながらリアルタイムで処理を行う柔軟な仕組みが不足していました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究は、最新の物体検出モデルYOLOv8と追跡アルゴリズムDeepSORTを統合し、入力映像の解像度に依存しない堅牢な計測手法を確立しました。特定の解像度に最適化された従来手法と異なり、多様な設置環境のカメラ映像でも安定したパフォーマンスを発揮できるのが特徴です。さらに、重複カウントを排除するための独自の処理フローを導入し、交通データの信頼性を飛躍的に高めています。

## 🎓 大学1年生向けの解説

道路のカメラ映像から「今、何台の車が通ったか」を自動で数えるAIの研究です。最新の「物を見つける技術」と「動くものを追いかける技術」を組み合わせています。すごいのは、映像が少し粗くても、カメラの種類が変わっても、間違えずに正確に数えられる点です。これにより、渋滞の予測や交通計画をより正確に立てることができるようになります。
