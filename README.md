# ギブラン氏の辞職に関するYouTubeコメントの感情分析におけるナイーブベイズとサポートベクトルマシンの比較

**Original Title**: *Perbandingan Naive Bayes dan Support Vector Machine pada Analisis Sentimen Komentar YouTube Pengunduran Diri Gibran*

> **💡 一言要約**: AIで政治への民意を解読、最適な分析手法を特定

| 項目 | 内容 |
|---|---|
| **著者** | AH Purnama, MR Narendra, FY Pamuji |
| **掲載誌** | JURNAL MULTIDISIPLIN ILMU AKADEMIK 2027 |
| **アラートキーワード** | SMOTE |
| **PDF** | [https://ejurnal.kampusakademik.co.id/index.php/jmia/article/download/14365/11764](https://ejurnal.kampusakademik.co.id/index.php/jmia/article/download/14365/11764) |
| **原文リンク** | [https://ejurnal.kampusakademik.co.id/index.php/jmia/article/download/14365/11764](https://ejurnal.kampusakademik.co.id/index.php/jmia/article/download/14365/11764) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 データの偏りによる誤差</b><br/>──────────────────────────────<br/>特定の感情に偏ったデータでは、少数派の意見が無視され正しく学習できない"]
    S2["<b>【2. 本研究の着眼点】 SMOTEによる均衡化</b><br/>──────────────────────────────<br/>少ない方のデータを人工的に増やし、モデルが全ての感情を平等に学べるようにした"]
    S3["<b>【3. 技術的な新規性】 統合パイプラインの実装</b><br/>──────────────────────────────<br/>データ補正と学習モデルを一貫して処理し、一貫性と再現性の高い分析を実現"]
    S4["<b>【4. 新規性による優位性】 高精度な世論の可視化</b><br/>──────────────────────────────<br/>不均衡データの影響を排除し、政治的事象に対する民意をより正確に判別可能にした"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

インドネシアの政治家ギブラン氏の辞任に対するYouTube上の反応を、ナイーブベイズとサポートベクトルマシン（SVM）を用いて分析した研究です。データの不均衡を解消するためにSMOTE法を活用し、特定の政治的事象に対する民意をどちらのモデルがより正確に分類できるかを評価しています。

## ❓ どんな問題に取り組んだか

政治的なイベントに関するSNSのコメントは膨大で、手動での分析は不可能です。また、特定の感情に偏った不均衡なデータセットを扱う場合、従来の機械学習モデルでは正確な分類が難しくなるという課題がありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究は、ギブラン氏の辞任という特定の政治的事象に焦点を当て、ナイーブベイズとSVMをSMOTE技術とパイプライン処理で統合して比較した点が特徴です。不均衡なデータに対するロバスト性を高めるため、近傍法（k=5）を用いたデータ増幅を最新のライブラリ環境で実装し、現実的な世論分析の精度向上に寄与しました。

## 🎓 大学1年生向けの解説

YouTubeのコメント欄に集まる大量の意見を、「賛成」か「反対」かAIを使って自動で仕分ける研究です。今回は、政治家の辞任というニュースに対する反応を使い、2種類の有名なAIの手法を戦わせました。コメントの数に偏りがあっても正しく判断できるように、データを調整する工夫を取り入れているのがポイントです。
