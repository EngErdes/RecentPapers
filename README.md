# 銀行顧客の離脱予測：機械学習アルゴリズムの比較、特徴量エンジニアリング、SMOTE、および閾値最適化による分析

**Original Title**: *… CHURN PERBANKAN MENGGUNAKAN PERBANDINGAN ALGORITMA MACHINE LEARNING, REKAYASA FITUR, SMOTE, OPTIMASI THRESHOLD, DAN …*

> **💡 一言要約**: 最新のAI技術で銀行顧客の離脱を正確に予測・分析

| 項目 | 内容 |
|---|---|
| **著者** | MR Faiq, U Mahmudah |
| **掲載誌** | Kohesi: Jurnal Sains dan Teknologi 2026 |
| **アラートキーワード** | SMOTE |
| **PDF** | [https://cibangsa.institute/index.php/kohesi/article/download/3197/3103](https://cibangsa.institute/index.php/kohesi/article/download/3197/3103) |
| **原文リンク** | [https://cibangsa.institute/index.php/kohesi/article/download/3197/3103](https://cibangsa.institute/index.php/kohesi/article/download/3197/3103) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 不均衡データと解釈性の不足</b><br/>──────────────────────────────<br/>離脱者の少なさによる精度低下と、AIの判断根拠が不透明であるという課題があった。"]
    S2["<b>【2. 本研究の着眼点】 複合的な最適化プロセス</b><br/>──────────────────────────────<br/>サンプリング、特徴量設計、判断閾値の3点を同時に最適化し、総合力を高める点に注目。"]
    S3["<b>【3. 技術的な新規性】 SMOTEとSHAPの統合</b><br/>──────────────────────────────<br/>データを補完して不均衡を解消し、SHAPを用いてモデルの判断理由を可視化した。"]
    S4["<b>【4. 新規性による優位性】 精度向上と実用性の確保</b><br/>──────────────────────────────<br/>閾値調整により予測の誤りを最小化し、離脱原因を特定することで具体的対策が可能に。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

銀行の収益維持に不可欠な顧客離脱（チャーン）を予測するため、複数の機械学習手法とデータ処理技術を組み合わせた最適モデルを提案しています。不均衡データへの対策としてSMOTEを用い、さらに予測の閾値最適化やSHAPによるモデルの可視化を行うことで、高精度かつ解釈性の高い予測を実現しました。

## ❓ どんな問題に取り組んだか

銀行業界では顧客維持が重要ですが、予測モデルの構築において「離脱者が極端に少ない」という不均衡データの問題や、データ間の複雑な関係性が課題となっていました。また、高性能なモデルほど予測の根拠が分かりにくいというブラックボックス化の問題も、実務での活用を妨げていました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の新規性は、特徴量エンジニアリング、不均衡データを補正するSMOTE、そして判断基準を調整する閾値最適化を統合した包括的なアプローチにあります。単に予測精度を競うだけでなく、SHAP（SHapley Additive exPlanations）を用いることで、どの顧客属性が離脱に影響を与えているかを定量的かつ視覚的に明らかにしました。これにより、先行研究で不十分だった「高精度な予測」と「ビジネス現場での説明性」の両立を高い次元で達成しています。

## 🎓 大学1年生向けの解説

銀行にとって、お客さんが利用をやめてしまう（離脱する）のを事前に防ぐことはとても大切です。しかし、実際にやめる人は全体の一部なので、AIに学習させるのが難しいという問題がありました。この研究では、少ないデータを人工的に増やしたり、AIの判断基準を細かく調整したりすることで、予測のズレを減らしました。さらに、AIが「なぜこの人はやめそうなのか」を人間にわかりやすく説明する工夫も取り入れています。
