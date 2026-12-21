# SMOTEと情報利得を活用したナイーブベイズによる政府予算政策の感情分析の最適化

**Original Title**: *Optimizing Sentiment Analysis of Government Budget Policies using SMOTE and Information Gain-based Naïve Bayes*

> **💡 一言要約**: AIが不均衡な意見を公平に分析し、予算評価の精度を向上

| 項目 | 内容 |
|---|---|
| **著者** | T Ridwan, IM Rohmah, JH Jaman, Z Haoyi |
| **掲載誌** | CoreID Journal 2026 |
| **アラートキーワード** | SMOTE |
| **PDF** | [https://www.journal.genintelektual.id/index.php/coreid/article/download/172/252](https://www.journal.genintelektual.id/index.php/coreid/article/download/172/252) |
| **原文リンク** | [https://www.journal.genintelektual.id/index.php/coreid/article/download/172/252](https://www.journal.genintelektual.id/index.php/coreid/article/download/172/252) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 データ不均衡とノイズの壁</b><br/>──────────────────────────────<br/>意見の偏りや不要な単語が、AIの感情分類の精度を下げていた。"]
    S2["<b>【2. 本研究の着眼点】 統計的補正と選択の融合</b><br/>──────────────────────────────<br/>少数の意見を増やすSMOTEと重要語を選ぶ情報利得を組み合わせた。"]
    S3["<b>【3. 技術的な新規性】 最適化された推論モデル</b><br/>──────────────────────────────<br/>データバランスと特徴量を最適化した上で、高精度な分類を行う仕組み。"]
    S4["<b>【4. 新規性による優位性】 政策評価の精度向上</b><br/>──────────────────────────────<br/>手法の統合により、従来よりも国民の感情を正確に捉えることに成功。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

本研究は、政府の予算政策に対する国民の反応を分析するため、データ不均衡を解消するSMOTEと特徴量選択を行う情報利得を組み合わせたナイーブベイズ手法を提案しています。実験の結果、これらの手法を統合することで、感情分類の精度が大幅に向上することが示されました。

## ❓ どんな問題に取り組んだか

政府の予算政策に対する意見データは、特定の感情に偏りがちな「データ不均衡」の問題を抱えています。また、分析に不要な単語データがノイズとなり、AIが正しく感情を分類できないという課題がありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の新規性は、データの不均衡を人工的に補正するSMOTEと、重要な情報を抽出する情報利得（Information Gain）をナイーブベイズに統合した点にあります。先行研究では単一の手法に頼ることが多かったのに対し、本手法はノイズ除去とデータ平準化を同時に行うことで、分類性能のボトルネックを解消しました。これにより、財政政策に対する多様な国民の声をより正確に把握することが可能になりました。

## 🎓 大学1年生向けの解説

国の予算の使い方について、人々がどう思っているかをAIに正しく理解させる研究です。AIの学習には、意見の数の偏りや、関係のない単語が混じると正確に判断できなくなるという弱点があります。この研究では、少ない意見を人工的に増やしてバランスを整え、本当に大事な言葉だけを選び抜く工夫をしました。その結果、AIは国民の本音をより正確に判別できるようになりました。
