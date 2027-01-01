# 再帰的潜在ディリクレ配分法：GraphRAGのための知識グラフ構築における新たなアプローチ

**Original Title**: *Recursive Latent Dirichlet Allocation: A Novel Approach to Knowledge Graph Construction for GraphRAG*

> **💡 一言要約**: 再帰的トピック分析で知識を整理しGraphRAGを高速化

| 項目 | 内容 |
|---|---|
| **著者** | A Ersezen, R Siebes |
| **アラートキーワード** | graph rag |
| **PDF** | [https://www.atillaersezen.com/static/media/bachelor-thesis.a69d4a440fe500809c2c.pdf](https://www.atillaersezen.com/static/media/bachelor-thesis.a69d4a440fe500809c2c.pdf) |
| **原文リンク** | [https://www.atillaersezen.com/static/media/bachelor-thesis.a69d4a440fe500809c2c.pdf](https://www.atillaersezen.com/static/media/bachelor-thesis.a69d4a440fe500809c2c.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 構築負荷と文脈の爆発</b><br/>──────────────────────────────<br/>GraphRAGは構築コストが高く、グラフ拡大で計算負荷が急増する"]
    S2["<b>【2. 本研究の着眼点】 再帰的なトピック分類</b><br/>──────────────────────────────<br/>LDAを用いて情報を階層的に分解し、意味のまとまりを作る発想"]
    S3["<b>【3. 技術的な新規性】 RLDAによるグラフ構築</b><br/>──────────────────────────────<br/>トピックモデルを繰り返し適用し、構造化された知識グラフを自動生成"]
    S4["<b>【4. 新規性による優位性】 広域推論での圧倒的性能</b><br/>──────────────────────────────<br/>複雑な関係性を要するタスクで、従来のRAGより高精度な回答を実現"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

本論文は、GraphRAGの基盤となる知識グラフ構築に「再帰的潜在ディリクレ配分法（RLDA）」を導入した新手法を提案しています。大規模なデータを階層的に構造化することで、従来のRAGでは困難だった複雑な関係性の把握と高精度な回答生成を実現しています。

## ❓ どんな問題に取り組んだか

従来のRAGは情報の断片的な検索に留まり、複雑な関連性の把握が困難でした。また、その解決策としてのGraphRAGは、グラフの構築コストが非常に高く、コンテキストの増大に伴う計算負荷が大きな課題となっていました。

## ✨ 何が新しい？何がすごい？（新規性）

統計的トピックモデルであるLDAを再帰的に適用（RLDA）し、文書群から自動的に階層的な知識グラフを構築する点が画期的です。これにより、単なるエンティティの抽出だけでなく、意味的なトピックの包含関係をグラフ構造に反映できます。実験では、広範な文脈理解を必要とするタスクにおいて、従来のRAGを大幅に上回る性能を示しました。

## 🎓 大学1年生向けの解説

AIに大量の書類を読み込ませて質問に答えさせる際、書類をバラバラに持つのではなく「目次」や「索引」のように整理して持たせるのがGraphRAGです。この研究では、難しい計算（RLDA）を使って、その整理整頓を自動で、しかも「話題の深さ」に合わせて階層的に行う方法を開発しました。これにより、AIは複雑な質問に対しても、どのトピックを見ればよいか素早く正確に判断できるようになります。
