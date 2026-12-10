# Agentic Viewsを用いた複雑なText-to-SQL変換

**Original Title**: *Complex Text-to-SQL with Agentic Views*

> **💡 一言要約**: エージェントが視点を絞り複雑なSQLを攻略

| 項目 | 内容 |
|---|---|
| **著者** | MT Pham, T Pham |
| **アラートキーワード** | one shot |
| **PDF** | [https://www.researchgate.net/profile/Trinh-Pham-26/publication/418824493_Complex_Text-to-SQL_with_Agentic_Views/links/6b12d477951bc63d56d918d1/Complex-Text-to-SQL-with-Agentic-Views.pdf](https://www.researchgate.net/profile/Trinh-Pham-26/publication/418824493_Complex_Text-to-SQL_with_Agentic_Views/links/6b12d477951bc63d56d918d1/Complex-Text-to-SQL-with-Agentic-Views.pdf) |
| **原文リンク** | [https://www.researchgate.net/profile/Trinh-Pham-26/publication/418824493_Complex_Text-to-SQL_with_Agentic_Views/links/6b12d477951bc63d56d918d1/Complex-Text-to-SQL-with-Agentic-Views.pdf](https://www.researchgate.net/profile/Trinh-Pham-26/publication/418824493_Complex_Text-to-SQL_with_Agentic_Views/links/6b12d477951bc63d56d918d1/Complex-Text-to-SQL-with-Agentic-Views.pdf) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 巨大スキーマの壁</b><br/>──────────────────────────────<br/>膨大なデータベース情報をAIが処理しきれず、誤変換やエラーが多発"]
    S2["<b>【2. 本研究の着眼点】 タスクの動的な分解</b><br/>──────────────────────────────<br/>複雑な問いを一度に解かず、必要な情報だけを抽出する工程を分離"]
    S3["<b>【3. 技術的な新規性】 Agentic Viewsの生成</b><br/>──────────────────────────────<br/>AIエージェントが質問に合わせて最適な「中間ビュー」を自動で再構成"]
    S4["<b>【4. 新規性による優位性】 高い実行精度の実現</b><br/>──────────────────────────────<br/>整理された視点を用いることで、エラーのない正確なSQL生成が可能に"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

大規模で複雑なデータベースに対するText-to-SQLにおいて、情報の過多による精度低下を解決する新フレームワーク「AV-SQL」を提案しました。AIが「エージェント的なビュー（Agentic Views）」を動的に生成してタスクを分解することで、複雑なクエリでも高い実行成功率を実現します。

## ❓ どんな問題に取り組んだか

データベースの構造（スキーマ）が巨大な場合、AIが一度に読み込めるコンテキストの限界を超えてしまいます。また、一度の処理で複雑なSQLを生成しようとすると、構文エラーやテーブル間の不正確な紐付けが発生し、実際に動作しないコードが出力されやすいという課題がありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の核心は、タスクを分解し「Agentic Views」という中間的なデータ表現を動的に構築する点にあります。先行研究がスキーマ全体を一度に処理しようとしたのに対し、AV-SQLは必要な情報だけを抽出・再構成したビューを作成してからSQLを組み立てます。このステップバイステップのアプローチにより、大規模スキーマにおける情報の混濁を防ぎ、既存手法を大幅に上回る正確性を達成しました。

## 🎓 大学1年生向けの解説

「このデータからこれを探して」とAIに頼むとき、元のデータ表が何百個もあるとAIは混乱して間違った答えを出してしまいます。そこで、この研究ではAIにまず「今回の質問を解くために必要な、使いやすいミニチュア版の表」を自分で作らせることにしました。料理に例えると、散らかった巨大な厨房で右往左往するのではなく、必要な材料と道具だけを手元に揃えてから調理を始めるような仕組みです。この工夫により、AIが複雑な命令でも間違えずに正しいプログラムを作れるようになりました。
