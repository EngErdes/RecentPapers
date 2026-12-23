# 合成少数派オーバーサンプリング技術を用いた決定木アルゴリズムの性能向上（ケーススタディ：学生の中退データ）

**Original Title**: *Improving the Performance of the Decision Tree Algorithm Using the Synthetic Minority Over-Sampling Technique (Case Study: Student Dropout Data)*

> **💡 一言要約**: SMOTEで不均衡を解消し学生の中退を精度高く予測

| 項目 | 内容 |
|---|---|
| **著者** | ZNR Santoso, H Mulyani |
| **掲載誌** | Journal of Information Technology and Its Utilization 2026 |
| **アラートキーワード** | SMOTE |
| **PDF** | [https://journal.mmtc.ac.id/index.php/jitu/article/download/6097/2211](https://journal.mmtc.ac.id/index.php/jitu/article/download/6097/2211) |
| **原文リンク** | [https://journal.mmtc.ac.id/index.php/jitu/article/download/6097/2211](https://journal.mmtc.ac.id/index.php/jitu/article/download/6097/2211) |
| **PDF版要約** | [README.pdf](./README.pdf) |

---

## 📊 新規性の図解（先行研究との違いと本研究のブレークスルー）

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 520, 'nodeSpacing': 18, 'rankSpacing': 28, 'padding': 14, 'curve': 'basis'}, 'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    S1["<b>【1. 先行研究の限界】 不均衡データの壁</b><br/>──────────────────────────────<br/>中退者が少ないためAIが正しく学習できず、予測が偏る課題があった。"]
    S2["<b>【2. 本研究の着眼点】 SMOTEによる補正</b><br/>──────────────────────────────<br/>少数派である中退者のデータを人工的に生成し、学習データの比率を改善。"]
    S3["<b>【3. 技術的な新規性】 厳密な統計的評価</b><br/>──────────────────────────────<br/>層化交差検証とt検定を用い、精度向上が偶然でないことを科学的に証明。"]
    S4["<b>【4. 新規性による優位性】 予測精度の確実な向上</b><br/>──────────────────────────────<br/>不均衡な学生データにおいて、決定木の識別能力を最大限に引き出した。"]
    S1 --> S2
    S2 --> S3
    S3 --> S4
    style S1 fill:#EFF6FF,stroke:#1E40AF,stroke-width:2px,color:#111827,rx:8,ry:8
    style S2 fill:#F0FDFA,stroke:#0F766E,stroke-width:2px,color:#111827,rx:8,ry:8
    style S3 fill:#F5F3FF,stroke:#6D28D9,stroke-width:2px,color:#111827,rx:8,ry:8
    style S4 fill:#FFF7ED,stroke:#C2410C,stroke-width:2px,color:#111827,rx:8,ry:8
```

## 📝 要約

学生の中退予測におけるデータの不均衡問題を解決するため、SMOTE技術を決定木アルゴリズムに適用した研究です。層化5分割交差検証や統計的な検定を用いることで、手法の有効性を厳密に評価し、予測精度の向上を実証しています。

## ❓ どんな問題に取り組んだか

学生の中退データは、継続する学生に比べて中退者が極端に少ない「不均衡データ」になりがちです。このため、従来の決定木では多数派のデータに引きずられ、本当に予測すべき中退者を正しく識別できないという課題がありました。

## ✨ 何が新しい？何がすごい？（新規性）

本研究の新規性は、SMOTEによるデータ補正を決定木に適用し、層化5分割交差検証と対応のあるt検定を組み合わせて統計的な信頼性を担保した点にあります。さらに、強力な手法であるランダムフォレストを比較対象とすることで、提案手法の有効な境界条件を明確にしました。不均衡な教育データに対する予測モデルの評価プロセスを構造化した点が大きな貢献です。

## 🎓 大学1年生向けの解説

大学を辞めてしまう学生をAIで見つける際、辞める人が少ないとAIは「誰も辞めない」と予測するだけで正解率が高くなってしまいます。これでは困るので、少ない中退者のデータを人工的に増やしてバランスを整える「SMOTE」という技を使いました。この工夫により、シンプルな決定木というAIでも、中退しそうな学生をより正確に見つけ出せるようになりました。
