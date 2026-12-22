# スマートシティ運用における時変マルチモード・プロジェクトスケジューリングのための異種グラフ強化学習

**Original Title**: *Heterogeneous graph reinforcement learning for time-varying multimode project scheduling in smart city operations*

> **💡 一言要約**: AIが都市の複雑な工事計画を最適化する

| 項目 | 内容 |
|---|---|
| **著者** | J Zhao, Z Xu |
| **掲載誌** | … International Conference on Intelligent Computing and … 2026 |
| **アラートキーワード** | rcpsp |
| **原文リンク** | [https://www.spiedigitallibrary.org/conference-proceedings-of-spie/14539/145390E/Heterogeneous-graph-reinforcement-learning-for-time-varying-multimode-project-scheduling/10.1117/12.3139369.short](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/14539/145390E/Heterogeneous-graph-reinforcement-learning-for-time-varying-multimode-project-scheduling/10.1117/12.3139369.short) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 従来手法のボトルネック</b><br/>──────────────────────────────<br/>静的な計画手法では、現場の急な状況変化やリソースの変動に即座に対応できない。"]
    S2["<b>【2. 本研究の着眼点】 新しい発想・アプローチ</b><br/>──────────────────────────────<br/>タスクと多種多様なリソースの関係を、異なる種類のノードを持つ異種グラフとして捉えた。"]
    S3["<b>【3. 技術的な新規性】 具体的な仕組み・工夫</b><br/>──────────────────────────────<br/>異種グラフ畳み込みと強化学習を組み合わせ、時間変化を考慮した行動選択を学習させた。"]
    S4["<b>【4. 新規性による優位性】 従来に対するブレークスルー</b><br/>──────────────────────────────<br/>複雑に絡み合う制約条件下でも、従来を凌駕する計算速度と高精度な計画立案を両立した。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

スマートシティにおけるインフラ整備やIoT配置などの複雑なプロジェクトを効率化するため、状況が時間変化する制約下での最適スケジューリング手法を提案しています。異種グラフを用いた強化学習モデルを導入することで、リソースの変動や複数の作業モードが絡み合う動的な環境に柔軟に対応します。

## ❓ どんな問題に取り組んだか

スマートシティの運用では、利用可能なリソースや作業の優先度が刻一刻と変化するため、従来の固定的なスケジューリング手法ではリアルタイムな対応が困難です。特に、複数の作業方法（モード）と複雑なリソース制約を同時に考慮しながら、効率的な計画を導き出す計算コストの高さが大きな課題となっています。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の最大の特徴は、タスクとリソースの複雑な関係を「異種グラフ」として定義し、強化学習（DRL）を用いて最適化する枠組みを構築した点にあります。従来の静的な手法や単一モードのモデルとは異なり、時間の経過に伴うリソースの増減や実行モードの切り替えをグラフ構造内で動的に処理できる点が画期的です。これにより、都市インフラの維持管理や物流施設の構築といった、大規模かつ不確実性の高いプロジェクトにおいて、既存手法を上回る効率性を実証しました。

## 🎓 大学1年生向けの解説

都市の工事やネットワークの設置は、天気や予算、人の動きによって状況がコロコロ変わるため、完璧な計画を立てるのは至難の業です。この研究では、工事の進め方や必要な道具の関係を「網の目（グラフ）」のような形でコンピュータに教え、AIに最適なスケジュールを考えさせる仕組みを作りました。AIが「今はどの道具を使って、どの作業を優先すべきか」を状況に合わせて瞬時に判断してくれます。これにより、スマートシティの建設がよりスムーズに進み、無駄な時間やコストを減らすことができるようになります。
