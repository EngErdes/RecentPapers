# PreemptWise: 生存モデルによる弾力的チェックポインティングと、ハイブリッドクラウド上の先取り可能GPUにおけるリスク認識に基づいた深層学習ジョブの配置

**Original Title**: *PreemptWise: Survival-Model-Guided Elastic Checkpointing and Risk-Aware Placement of Distributed Deep Learning Jobs on Preemptible GPUs across Hybrid …*

> **💡 一言要約**: 中断に強い！GPUの動的確保で深層学習を加速

| 項目 | 内容 |
|---|---|
| **著者** | E Dhiravidachelvi, RM Joany, J Cypto |
| **掲載誌** | 2026 |
| **アラートキーワード** | distributed deep learning ... |
| **PDF** | [https://assets-eu.researchsquare.com/files/rs-11812203/v1_covered_0beda2ba-dffd-4e59-97d4-414135437ff5.pdf?c=1796448438](https://assets-eu.researchsquare.com/files/rs-11812203/v1_covered_0beda2ba-dffd-4e59-97d4-414135437ff5.pdf?c=1796448438) |
| **原文リンク** | [https://www.researchsquare.com/article/rs-11812203/latest.pdf](https://www.researchsquare.com/article/rs-11812203/latest.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 中断による再起動のロス</b><br/>──────────────────────────────<br/>1台の停止でジョブ全体が止まり、復旧に多大な時間とコストを要していた。"]
    S2["<b>【2. 本研究の着眼点】 生存予測と柔軟な伸縮</b><br/>──────────────────────────────<br/>各GPUの停止時期を予測し、ジョブを止めずに規模を変えて継続する発想。"]
    S3["<b>【3. 技術的な新規性】 生存モデル型スケジューラ</b><br/>──────────────────────────────<br/>生存確率に基づく配置と、動的な弾力的チェックポインティングを統合。"]
    S4["<b>【4. 新規性による優位性】 資源効率と学習速度の向上</b><br/>──────────────────────────────<br/>中断リスクを回避しつつ、安価なリソースを最大限使い切り学習時間を短縮。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

PreemptWiseは、クラウドのスポットインスタンスのような中断リスクのあるGPUを用いて、分散深層学習を効率化するスケジューラです。一部のGPUが回収された際にジョブ全体を再起動するのではなく、動的に計算規模を縮小・拡張（エラスティック化）し、学習を継続させます。

## ❓ どんな問題に取り組んだか

安価なスポットGPUは突然回収（プリエンプション）されるリスクがあり、従来の学習手法では一部の停止がジョブ全体の停止と再起動を招いていました。これにより、チェックポイントからの復旧に多大な時間と計算コストの浪費が発生するという課題がありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の新規性は、生存解析モデルを用いて各GPUの回収リスクを予測し、リスクを考慮した最適なジョブ配置（Risk-Aware Placement）を行う点にあります。さらに、一部のノードが消失しても学習を止めずに規模を縮小し、新たなリソースが確保できれば即座に拡張する「弾力的（Elastic）なチェックポインティング」を実現しました。これにより、ハイブリッドクラウド環境において中断の影響を最小限に抑えつつ、リソース利用効率を最大化しています。

## 🎓 大学1年生向けの解説

AIを学習させるための高性能なマシン（GPU）は非常に高価ですが、安く借りられる代わりに「急に返却を求められる」というプランがあります。これまでは、1台でも返却が必要になるとチーム全体の作業を最初からやり直していましたが、この研究はその無駄をなくしました。一部のマシンが使えなくなっても、残ったメンバーだけで賢く作業を続け、新しいマシンが空いたらすぐに追加して作業を早めるという、柔軟なチームプレーを可能にした仕組みです。
