# WhyUnsat：実用的な充足不能性説明ツール

**Original Title**: *WhyUnsat: a practical explanation tool*

> **💡 一言要約**: 複雑な計画の「失敗理由」を高速に特定する

| 項目 | 内容 |
|---|---|
| **著者** | R Nieuwenhuis, A Oliveras Llunell… |
| **掲載誌** | … International Conference on … 2026 |
| **アラートキーワード** | rcpsp |
| **PDF** | [https://upcommons.upc.edu/bitstreams/dfd4cb90-5e45-4b02-8a94-fa33206984bd/download](https://upcommons.upc.edu/bitstreams/dfd4cb90-5e45-4b02-8a94-fa33206984bd/download) |
| **原文リンク** | [https://upcommons.upc.edu/bitstreams/dfd4cb90-5e45-4b02-8a94-fa33206984bd/download](https://upcommons.upc.edu/bitstreams/dfd4cb90-5e45-4b02-8a94-fa33206984bd/download) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 大規模解析の遅延</b><br/>──────────────────────────────<br/>複雑な問題では矛盾原因の特定に時間がかかりすぎて、実務で使えない課題があった。"]
    S2["<b>【2. 本研究の着眼点】 実用的な説明の重視</b><br/>──────────────────────────────<br/>単なる論理的な最小単位ではなく、人間が直感的に理解できる説明の構成に着目した。"]
    S3["<b>【3. 技術的な新規性】 RCPSP特化型アルゴリズム</b><br/>──────────────────────────────<br/>スケジューリング問題固有の構造を解析エンジンに組み込み、探索を劇的に高速化。"]
    S4["<b>【4. 新規性による優位性】 巨大な問題の即時解析</b><br/>──────────────────────────────<br/>200タスク規模の複雑な計画でも、実行不可能な理由を即座に特定・提示できる。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

複雑なスケジューリング問題（RCPSP）において、解が存在しない場合に「なぜ不可能なのか」を特定・説明する実用的なツール「WhyUnsat」を提案しています。200個のタスクを含むような大規模な事例でも、高速に矛盾の根本原因を抽出することが可能です。

## ❓ どんな問題に取り組んだか

リソース制約のあるプロジェクトスケジューリング（RCPSP）は非常に複雑で、制約が厳しすぎて計画が成立しない（充足不能）場合、どの条件が矛盾の主因であるかを突き止めるのは極めて困難でした。

## ✨ 何が新しい？何がすごい？（新規性）

本研究は、単なる論理的な最小矛盾集合（MUS）の抽出に留まらず、実務者が理解しやすい形式で説明を生成する「WhyUnsat」を開発しました。RCPSP特有の構造を利用した最適化により、200タスク規模の巨大な問題でも実用的な時間内に解析を実行できます。計算機的な正しさだけでなく、人間の意思決定を支援する「説明可能性」に焦点を当てた点が主要な貢献です。

## 🎓 大学1年生向けの解説

「たくさんの人が働いているけれど、部屋が足りないし時間も間に合わない」というような、どうしても解決できないスケジュール問題があります。この研究は、膨大な条件の中から「この仕事とあの仕事が重なっているのが原因です」という矛盾の正体を一瞬で見つけてくれるツールを作りました。これまでだと原因探しに何日もかかっていたような複雑なパズルを、AIがサッと解き明かしてくれるようなイメージです。これを使えば、無理な計画をどう修正すればいいかがすぐに分かるようになります。
